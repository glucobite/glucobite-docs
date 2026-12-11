# Datové modely a REST klient darování

[Uživatelský postup](../../uzivatel/darovani-dat.md) · [Technický tok](../../technika/darovani-dat-mobil.md)

Tato reference popisuje 90 jednotlivých definic a 106 doplňkových polí. Aktuální pracovní snímek z 25. 10. 2026 navazuje na datovaný historický rozbor core107: tři nové zdrojové otisky mají jediný nový úspěšný pasivní AST se 113 definicemi a 110 poli. Původní identity zůstávají zachované. První neúspěšný start nástroje skončil před otevřením zdrojů a je uchován odděleně; žádný dřívější úspěšný parser se neopakoval. Aplikace ani test nebyly vykonány. Ostatní dříve přijaté definice v tomto dokumentu si zachovávají původní důkaz. Pole se nepřičítají jako funkce. [Souvislý technický kontrakt](../../technika/darovani-dat-mobil-core.md) rozlišuje modelové příznaky od doručení; dostupnost konkrétní instalace určuje [matice vydání](../../zmeny/vydani.md).

- [Řízení stavu a trezor odvolacího kódu](darovani-dat-rizeni.md)
- [Hlavní stránka a změna nastavení darování](darovani-dat-stranka.md)
- [Sedmikrokový průvodce darováním](darovani-dat-pruvodce.md)
- [Texty, kategorie a karta odvolacího kódu](darovani-dat-komponenty.md)
- [Zdrojové testy mobilního darování](darovani-dat-testy.md)

## Jednotlivé definice

<a id="symbol-2d7c5d15a30acae7"></a>

### `_bool`

**ID:** `SYMBOL-2d7c5d15a30acae7` · **Druh:** function · **Zdroj:** `mobile/lib/data/models/donation_models.dart:107–107`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool? _bool(dynamic v)
```

**Účel:** Přijme jen skutečný JSON boolean a ostatní typy označí jako neznámé.

**Vstupy:** Libovolná hodnota dynamic; nemá medicínskou jednotku.

**Výstup:** bool nebo null.

**Postup:** Při v is bool vrátí v, jinak null.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Řetězce true/false a čísla 0/1 nepřevádí. Factory volající může null následně nahradit vlastním false.

**Volající a návaznosti:** Factory kategorií, nastavení včetně kontaktu/domácnosti, stavu, zapnutí a odvolání.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-8757d9edeea06fb5"></a>

### `_int`

**ID:** `SYMBOL-8757d9edeea06fb5` · **Druh:** function · **Zdroj:** `mobile/lib/data/models/donation_models.dart:109–115`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
int? _int(dynamic v)
```

**Účel:** Převede číselné nebo celočíselné textové pole odpovědi na int.

**Vstupy:** dynamic; význam jednotky určuje pole: ID, počet, bajty nebo dny.

**Výstup:** int nebo null; převod double může vyhodit výjimku.

**Postup:** Bool odmítne, int vrátí přímo, double zaokrouhlí round, String ořízne a zkusí int.tryParse; ostatní null.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Nekonečno a NaN nemají ochranu před round. Text 3.0 není celočíselný text. Neověřuje kladnost, horní mez ani význam počtu.

**Volající a návaznosti:** _counts a numerické položky DonationSettings, DonationPackage, DonationPreview, DonationRevokeResult a DonationRevocationSendResult.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-cf3426088166ce2c"></a>

### `_str`

**ID:** `SYMBOL-cf3426088166ce2c` · **Druh:** function · **Zdroj:** `mobile/lib/data/models/donation_models.dart:117–121`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
String? _str(dynamic v)
```

**Účel:** Převezme textové pole nebo číselný identifikátor jako řetězec.

**Vstupy:** dynamic; bez jednotky.

**Výstup:** Neprázdný String, text čísla nebo null.

**Postup:** String ponechá, jen skutečně prázdný nahradí null; num převede toString; ostatní null.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Neprovádí trim, filtr délky ani kontrolu ID. Samotné mezery jsou platným neprázdným String; číslo 0 dává text 0.

**Volající a návaznosti:** Všechny textové factory položky a podmínky katalogu nebo removed.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-50616c742cc7e046"></a>

### `_date`

**ID:** `SYMBOL-50616c742cc7e046` · **Druh:** function · **Zdroj:** `mobile/lib/data/models/donation_models.dart:123–126`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
DateTime? _date(dynamic v)
```

**Účel:** Pokusí se načíst časové pole, které server poslal jako text.

**Vstupy:** dynamic; očekávaný text data/času.

**Výstup:** DateTime nebo null.

**Postup:** Odmítne netext a prázdno, jinak DateTime.tryParse.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Neurčuje chybějící pásmo, neověřuje pořadí termínů ani stáří. Epochové číslo se nepřijme.

**Volající a návaznosti:** Časová pole nastavení, balíčku včetně sent_at, stavu včetně last_sent_at, zapnutí a DonationSendResult.fromJson.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-06a59227edd4021c"></a>

### `_map`

**ID:** `SYMBOL-06a59227edd4021c` · **Druh:** function · **Zdroj:** `mobile/lib/data/models/donation_models.dart:128–132`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Map<String, dynamic> _map(dynamic v)
```

**Účel:** Připraví mapu s textovými klíči pro tolerantní čtení vnořené odpovědi.

**Vstupy:** dynamic; Map s libovolnými klíči nebo jiný typ.

**Výstup:** Nová mapa String→dynamic, jinak prázdná konstantní mapa.

**Postup:** U Map projde entries, každý klíč převede toString a hodnotu zachová; jinak vrátí prázdnou mapu.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Různé klíče mohou po toString splynout. Nevaliduje strukturu hodnot ani nezachytí chybu cizího toString.

**Volající a návaznosti:** _counts, _bools a vnořená pole všech JSON factory metod.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-404acaa9307f433c"></a>

### `_list`

**ID:** `SYMBOL-404acaa9307f433c` · **Druh:** function · **Zdroj:** `mobile/lib/data/models/donation_models.dart:134–134`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
List<dynamic> _list(dynamic v)
```

**Účel:** Rozliší skutečný seznam od jiného tvaru pole odpovědi.

**Vstupy:** dynamic.

**Výstup:** Původní List nebo prázdný konstantní seznam.

**Postup:** Při v is List vrátí tentýž objekt; jinak const [].

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Nekopíruje obsah a neověřuje prvky. Prázdný výsledek může znamenat chybějící či chybný tvar, ne doloženou nulu na serveru.

**Volající a návaznosti:** DonationStatus.fromJson pro recipients/catalog, DonationPreview.fromJson pro removed a DonationDocuments.fromJson pro documents.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-645c8407088f7fd3"></a>

### `_counts`

**ID:** `SYMBOL-645c8407088f7fd3` · **Druh:** function · **Zdroj:** `mobile/lib/data/models/donation_models.dart:136–143`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Map<String, int> _counts(dynamic v)
```

**Účel:** Z odpovědi vybere parsovatelné počty jednotlivých exportních položek.

**Vstupy:** dynamic mapa; hodnoty jsou počty záznamů podle serveru.

**Výstup:** Nová Map<String,int>.

**Postup:** Přes _map projde klíče a callbackem uloží jen výsledek _int odlišný od null.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Nezavádí nuly za chybějící klíče, ale celý nečitelný vstup je prázdná mapa. Záporné počty ani neomezenou velikost neodmítá; nonfinite double může převod přerušit.

**Volající a návaznosti:** DonationPackage.fromJson a DonationPreview.fromJson.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-2c6ef6cac65d6d1e"></a>

### `_counts.@forEach:1`

**ID:** `SYMBOL-2c6ef6cac65d6d1e` · **Druh:** callback · **Zdroj:** `mobile/lib/data/models/donation_models.dart:138–141`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
(k, dynamic x)
```

**Stabilní role callbacku:** `donation.mobile.donation-models.zapise-jeden-parsovatelny-pocet-do-vznikajici-mapy`.

**Účel:** Zapíše jeden parsovatelný počet do vznikající mapy.

**Vstupy:** Klíč k, hodnota x a zachycená mapa out.

**Výstup:** void; případně out[k]=n.

**Postup:** Zavolá _int(x); pokud výsledek není null, přiřadí jej pod klíč. Číselná nula se tím nevynechá.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Null položku vynechá; nezachytí výjimku _int a neověří nezápornost.

**Volající a návaznosti:** _counts prostřednictvím Map.forEach.

**Čas a souběh:** Synchronní callback nad jedním záznamem; nemění původní odpověď.
<a id="symbol-134d604d0d928798"></a>

### `_bools`

**ID:** `SYMBOL-134d604d0d928798` · **Druh:** function · **Zdroj:** `mobile/lib/data/models/donation_models.dart:145–151`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Map<String, bool> _bools(dynamic v)
```

**Účel:** Vybere jen skutečné booleany uloženého výběru kategorií.

**Vstupy:** dynamic mapa nastavení categories.

**Výstup:** Nová Map<String,bool>.

**Postup:** Přes _map a forEach zkopíruje pouze hodnoty typu bool.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Chybějící a špatně typované klíče zůstanou nepřítomné. Nedefinuje tím výchozí volbu ani jádro.

**Volající a návaznosti:** DonationSettings.fromJson.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-3bdf1500e2b15d7d"></a>

### `_bools.@forEach:1`

**ID:** `SYMBOL-3bdf1500e2b15d7d` · **Druh:** callback · **Zdroj:** `mobile/lib/data/models/donation_models.dart:147–149`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
(k, dynamic x)
```

**Stabilní role callbacku:** `donation.mobile.donation-models.prevezme-jeden-boolean-ulozene-kategorie-bez-prevodu`.

**Účel:** Převezme jeden boolean uložené kategorie bez převodů.

**Vstupy:** Klíč k, dynamic x a lokální mapa out.

**Výstup:** void; při bool uloží out[k]=x.

**Postup:** Jediná kontrola x is bool a přímé přiřazení.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Text true a čísla se vynechají; callback neověřuje známý název kategorie.

**Volající a návaznosti:** _bools v Map.forEach.

**Čas a souběh:** Synchronní práce v paměti, nikoli změna uživatelské preference.
<a id="symbol-1795f23552915ad8"></a>

### `DonationRisk`

**ID:** `SYMBOL-1795f23552915ad8` · **Druh:** enum · **Zdroj:** `mobile/lib/data/models/donation_models.dart:155–157`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
enum DonationRisk
```

**Účel:** Vymezuje čtyři prezentační úrovně rizika darované kategorie.

**Vstupy:** Pojmenované hodnoty nizke, stredni, vysoke, nezname.

**Výstup:** Enum používaný katalogem a ikonami nebo texty UI.

**Postup:** Samotný enum nabízí tři známé úrovně a výslovně neznámou větev.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Nejde o klinické skóre ani nezávislé posouzení skutečného rizika konkrétních dat.

**Volající a návaznosti:** DonationCategory, parseDonationRisk a KategoriePrepinace.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-f905500dff6ade10"></a>

### `parseDonationRisk`

**ID:** `SYMBOL-f905500dff6ade10` · **Druh:** function · **Zdroj:** `mobile/lib/data/models/donation_models.dart:159–179`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
DonationRisk parseDonationRisk(dynamic v)
```

**Účel:** Převede serverový popis rizika do enumu a zachová neznámou variantu.

**Vstupy:** dynamic; známé texty nebo emoji, bez jednotky.

**Výstup:** DonationRisk.

**Postup:** Text trimuje a zmenší písmena. low/green/nizke/🟢→nizke, medium/yellow/stredni/🟡→stredni, high/red/vysoke/🔴→vysoke; ostatní nezname.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Nepřijímá libovolné překlady ani číselné skóre. Neznámé nepovažuje za nízké.

**Volající a návaznosti:** DonationCategory.fromJson.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-43420ccb83c2b49e"></a>

### `DonationCategory`

**ID:** `SYMBOL-43420ccb83c2b49e` · **Druh:** class · **Zdroj:** `mobile/lib/data/models/donation_models.dart:181–211`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationCategory
```

**Účel:** Popisuje jednu serverem nabízenou kategorii a její prezentační vlastnosti.

**Vstupy:** key String, defaultOn bool, risk DonationRisk a hasData bool?.

**Výstup:** Datový objekt DonationCategory.

**Postup:** Uchovává pole; přímý konstruktor a JSON factory mají rozdílné přijímací podmínky.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Neznámý klíč zůstává možný; null hasData není údaj žádná data. defaultOn sám nerozhoduje o první volbě známých volitelných kategorií.

**Volající a návaznosti:** DonationStatus.catalog a KategoriePrepinace.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-6f18ac4662d71587"></a>

### `DonationCategory.new`

**ID:** `SYMBOL-6f18ac4662d71587` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:183–188`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationCategory({ required this.key, required this.defaultOn, required this.risk, this.hasData, })
```

**Účel:** Vytvoří DonationCategory z již připravených hodnot.

**Vstupy:** key String, defaultOn bool, risk DonationRisk a hasData bool?.

**Výstup:** Nová instance DonationCategory.

**Postup:** Přímé přiřazení argumentů. První tři údaje jsou required, hasData má null.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Konstruktor neověřuje pravdivost serverových údajů a nedělá hluboké kopie předaných seznamů či map. Neznámý klíč zůstává možný; null hasData není údaj žádná data. defaultOn sám nerozhoduje o první volbě známých volitelných kategorií.

**Volající a návaznosti:** DonationCategory.fromJson; přímé syntetické konstrukce a volající v mobilu.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-f4d28ca5f88c351d"></a>

### `DonationCategory.fromJson`

**ID:** `SYMBOL-f4d28ca5f88c351d` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:190–195`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
factory DonationCategory.fromJson(Map<String, dynamic> j)
```

**Účel:** Z odpovědi sestaví DonationCategory podle konkrétních polí a náhradních hodnot.

**Vstupy:** Map<String,dynamic>; key String, defaultOn bool, risk DonationRisk a hasData bool?.

**Výstup:** Nová instance DonationCategory.

**Postup:** key přes _str nebo prázdný text, default přes _bool nebo false, risk přes parseDonationRisk, has_data přes _bool.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Neznámý klíč zůstává možný; null hasData není údaj žádná data. defaultOn sám nerozhoduje o první volbě známých volitelných kategorií.

**Volající a návaznosti:** DonationStatus.catalog a KategoriePrepinace.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-2e4a8ad6d589ca58"></a>

### `DonationCategory.volitelna`

**ID:** `SYMBOL-2e4a8ad6d589ca58` · **Druh:** getter · **Zdroj:** `mobile/lib/data/models/donation_models.dart:207–207`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool get volitelna
```

**Účel:** Určí, zda klíč patří mezi devět známých volitelných kategorií včetně cycle.

**Vstupy:** Vlastní key a kDonationOptionalCategories.

**Výstup:** bool.

**Postup:** Přesná membership kontrola množiny.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Neznámá budoucí kategorie se tím automaticky nestává volitelnou a může použít default z katalogu.

**Volající a návaznosti:** DonationStatus.vychoziVyber.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-708aed9733802fc2"></a>

### `DonationCategory.povinna`

**ID:** `SYMBOL-708aed9733802fc2` · **Druh:** getter · **Zdroj:** `mobile/lib/data/models/donation_models.dart:209–210`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool get povinna
```

**Účel:** Rozpozná šest povinných kategorií jádra.

**Vstupy:** Vlastní key a kDonationCoreCategories.

**Výstup:** bool.

**Postup:** Přesná membership kontrola množiny.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Nevytváří chybějící katalogovou položku ani nekontroluje skutečný obsah exportu.

**Volající a návaznosti:** DonationStatus.vychoziVyber a KategoriePrepinace.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-4b95891ceba8c0dc"></a>

### `DonationRecipient`

**ID:** `SYMBOL-4b95891ceba8c0dc` · **Druh:** class · **Zdroj:** `mobile/lib/data/models/donation_models.dart:213–225`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationRecipient
```

**Účel:** Uchovává popisek příjemce a krátký otisk jeho klíče pro porovnání v UI.

**Vstupy:** label a fingerprint jsou String.

**Výstup:** Datový objekt DonationRecipient.

**Postup:** Uchovává pole; přímý konstruktor a JSON factory mají rozdílné přijímací podmínky.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Mobil zde neověřuje kryptografický klíč, délku otisku ani oprávnění příjemce. Zobrazení otisku není sdílení souboru.

**Volající a návaznosti:** DonationStatus.recipients a krok účelu průvodce.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-7c5bb2b9d87d864b"></a>

### `DonationRecipient.new`

**ID:** `SYMBOL-7c5bb2b9d87d864b` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:215–215`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationRecipient({required this.label, required this.fingerprint})
```

**Účel:** Vytvoří DonationRecipient z již připravených hodnot.

**Vstupy:** label a fingerprint jsou String.

**Výstup:** Nová instance DonationRecipient.

**Postup:** Přímé přiřazení argumentů. Obě pole jsou required.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Konstruktor neověřuje pravdivost serverových údajů a nedělá hluboké kopie předaných seznamů či map. Mobil zde neověřuje kryptografický klíč, délku otisku ani oprávnění příjemce. Zobrazení otisku není sdílení souboru.

**Volající a návaznosti:** DonationRecipient.fromJson; přímé syntetické konstrukce a volající v mobilu.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-45fa53247faeeed8"></a>

### `DonationRecipient.fromJson`

**ID:** `SYMBOL-45fa53247faeeed8` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:217–221`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
factory DonationRecipient.fromJson(Map<String, dynamic> j)
```

**Účel:** Z odpovědi sestaví DonationRecipient podle konkrétních polí a náhradních hodnot.

**Vstupy:** Map<String,dynamic>; label a fingerprint jsou String.

**Výstup:** Nová instance DonationRecipient.

**Postup:** label přes _str nebo ?, fingerprint_short přes _str nebo ?.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Mobil zde neověřuje kryptografický klíč, délku otisku ani oprávnění příjemce. Zobrazení otisku není sdílení souboru.

**Volající a návaznosti:** DonationStatus.recipients a krok účelu průvodce.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-13c53f0b0203b560"></a>

### `DonationSettings`

**ID:** `SYMBOL-13c53f0b0203b560` · **Druh:** class · **Zdroj:** `mobile/lib/data/models/donation_models.dart:227–284`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationSettings
```

**Účel:** Uchovává uloženou volbu darování a plánovací metadata ze serveru.

**Vstupy:** enabled bool?, categories Map<String,bool>, intervalDays int? ve dnech, nextDueAt/lastPackageAt DateTime?, lastReasonCode String?, contactOptIn/shareHousehold bool? a contactEmail String?.

**Výstup:** Datový objekt DonationSettings.

**Postup:** Uchovává pole; přímý konstruktor a JSON factory mají rozdílné přijímací podmínky.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Kontakt/domácnost při chybějícím či nebool údaji zůstávají null, což UI používá jako dostupnost voleb. Objekt nekontroluje platnost e-mailu, interval ani pravdivost serverového stavu; přímý konstruktor nedělá hlubokou kopii categories.

**Volající a návaznosti:** DonationStatus.settings, DonationApiClient.putSettings a stránka stavu.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-63793e205e3ea25f"></a>

### `DonationSettings.new`

**ID:** `SYMBOL-63793e205e3ea25f` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:229–239`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationSettings({ this.enabled, this.categories = const {}, this.intervalDays, this.nextDueAt, this.lastPackageAt, this.lastReasonCode, this.contactOptIn, this.contactEmail, this.shareHousehold, })
```

**Účel:** Vytvoří DonationSettings z již připravených hodnot.

**Vstupy:** enabled bool?, categories Map<String,bool>, intervalDays int? ve dnech, nextDueAt/lastPackageAt DateTime?, lastReasonCode String?, contactOptIn/shareHousehold bool? a contactEmail String?.

**Výstup:** Nová instance DonationSettings.

**Postup:** Přímé přiřazení argumentů. Všechna pole nullable kromě categories s const {}.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Kontakt/domácnost při chybějícím či nebool údaji zůstávají null, což UI používá jako dostupnost voleb. Objekt nekontroluje platnost e-mailu, interval ani pravdivost serverového stavu; přímý konstruktor nedělá hlubokou kopii categories.

**Volající a návaznosti:** DonationSettings.fromJson, sVolbami, výchozí DonationStatus a přímé syntetické konstrukce.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-30178404a0b44dd3"></a>

### `DonationSettings.fromJson`

**ID:** `SYMBOL-30178404a0b44dd3` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:241–251`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
factory DonationSettings.fromJson(Map<String, dynamic> j)
```

**Účel:** Z odpovědi sestaví DonationSettings podle konkrétních polí a náhradních hodnot.

**Vstupy:** Map<String,dynamic>; enabled bool?, categories Map<String,bool>, intervalDays int? ve dnech, nextDueAt/lastPackageAt DateTime?, lastReasonCode String?, contactOptIn/shareHousehold bool? a contactEmail String?.

**Výstup:** Nová instance DonationSettings.

**Postup:** enabled/contact_opt_in/share_household čte pouze přes _bool; categories přes _bools, interval_days přes _int, dva časy přes _date, last_reason_code a contact_email přes _str. Chybějící kontaktní pole nezamění za false.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Kontakt/domácnost při chybějícím či nebool údaji zůstávají null, což UI používá jako dostupnost voleb. Objekt nekontroluje platnost e-mailu, interval ani pravdivost serverového stavu; přímý konstruktor nedělá hlubokou kopii categories.

**Volající a návaznosti:** DonationStatus.settings, DonationApiClient.putSettings a stránka stavu.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-131064a8cfddd957"></a>

### `DonationPackage`

**ID:** `SYMBOL-131064a8cfddd957` · **Druh:** class · **Zdroj:** `mobile/lib/data/models/donation_models.dart:290–365`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationPackage
```

**Účel:** Popisuje záznam serverového balíčku včetně typu, průběhu a metadat souboru.

**Vstupy:** id int?, donationId/kind/status/reasonCode String?, časy DateTime?, posunuté období jako String?, counts Map<String,int>, sizeBytes int? v bajtech, sha256Short String? a downloadedAt DateTime?. Navíc sentAt DateTime? a sendError String? popisují serverovou odpověď o schránce.

**Výstup:** Datový objekt DonationPackage.

**Postup:** Uchovává pole; přímý konstruktor a JSON factory mají rozdílné přijímací podmínky. jeOdeslan čte sentAt nebo status sent, jeKeStazeni čte ready nebo sent; jePripraven zůstává pouze ready.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Null ID není nula. Nevaliduje stavový automat, velikost, hash ani existenci souboru; downloadedAt a sentAt jsou samostatná metadata, nikoli potvrzení koncového výzkumného importu.

**Volající a návaznosti:** DonationStatus.lastPackage, API seznam/build/revoke a _BalicekKarta.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-41654e929196fb44"></a>

### `DonationPackage.new`

**ID:** `SYMBOL-41654e929196fb44` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:292–308`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationPackage({ required this.id, this.donationId, this.kind, this.status, this.reasonCode, this.createdAt, this.readyAt, this.periodFrom, this.periodTo, this.counts = const {}, this.sizeBytes, this.sha256Short, this.downloadedAt, this.sentAt, this.sendError, })
```

**Účel:** Vytvoří DonationPackage z již připravených hodnot.

**Vstupy:** id int?, donationId/kind/status/reasonCode String?, časy DateTime?, posunuté období jako String?, counts Map<String,int>, sizeBytes int? v bajtech, sha256Short String? a downloadedAt DateTime?. Navíc sentAt DateTime? a sendError String? popisují serverovou odpověď o schránce.

**Výstup:** Nová instance DonationPackage.

**Postup:** Přímé přiřazení argumentů. id je required i když nullable; ostatní null, counts const {}.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Null ID není nula. Nevaliduje stavový automat, velikost, hash ani existenci souboru; downloadedAt a sentAt jsou samostatná metadata, nikoli potvrzení koncového výzkumného importu.

**Volající a návaznosti:** DonationPackage.fromJson; přímé syntetické konstrukce a volající v mobilu.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-b0fe5221246764e9"></a>

### `DonationPackage.fromJson`

**ID:** `SYMBOL-b0fe5221246764e9` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:310–329`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
factory DonationPackage.fromJson(Map<String, dynamic> j)
```

**Účel:** Z odpovědi sestaví DonationPackage podle konkrétních polí a náhradních hodnot.

**Vstupy:** Map<String,dynamic>; id int?, donationId/kind/status/reasonCode String?, časy DateTime?, posunuté období jako String?, counts Map<String,int>, sizeBytes int? v bajtech, sha256Short String? a downloadedAt DateTime?. Navíc sentAt DateTime? a sendError String? popisují serverovou odpověď o schránce.

**Výstup:** Nová instance DonationPackage.

**Postup:** period_shifted převede _map; numerická pole přes _int, counts přes _counts, texty přes _str. Časy včetně sent_at načte _date a send_error přes _str. Posunuté from/to zachová jako text.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Null ID není nula. Nevaliduje stavový automat, velikost, hash ani existenci souboru; downloadedAt a sentAt jsou samostatná metadata, nikoli potvrzení koncového výzkumného importu.

**Volající a návaznosti:** DonationStatus.lastPackage, API seznam/build/revoke a _BalicekKarta.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-89096a4b8f3152b7"></a>

### `DonationPackage.jeOdvolani`

**ID:** `SYMBOL-89096a4b8f3152b7` · **Druh:** getter · **Zdroj:** `mobile/lib/data/models/donation_models.dart:359–359`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool get jeOdvolani
```

**Účel:** Rozliší odvolací zprávu od ostatních druhů balíčku.

**Vstupy:** Vlastní kind String?.

**Výstup:** bool.

**Postup:** Vrátí kind == revocation.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Null a neznámý druh vrací false; neprokazuje obsah ani platné odvolání.

**Volající a návaznosti:** Download fallback přípony a zobrazení nebo akce balíčku.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-00dd1dce7e432f0f"></a>

### `DonationPackage.jePripraven`

**ID:** `SYMBOL-00dd1dce7e432f0f` · **Druh:** getter · **Zdroj:** `mobile/lib/data/models/donation_models.dart:360–360`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool get jePripraven
```

**Účel:** Ověří přesný prezentační stav ready.

**Vstupy:** Vlastní status String?.

**Výstup:** bool.

**Postup:** Vrátí status == ready.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Nekontroluje existenci souboru, oprávnění, ID ani úspěšné stažení.

**Volající a návaznosti:** _BalicekKarta, _OdvolanoDialog a nové zjistitOdvolaniPredVymazem/_zajistiBalicek; neprovádí kontrolu skutečného souboru.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-73d272ad89e64b53"></a>

### `DonationStatus`

**ID:** `SYMBOL-73d272ad89e64b53` · **Druh:** class · **Zdroj:** `mobile/lib/data/models/donation_models.dart:367–495`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationStatus
```

**Účel:** Uchovává hlavní odpověď o dostupnosti, nastavení, identitě a katalogu darování.

**Vstupy:** Dostupnost a hlavní enabled bool; nullable důvod, souhlas, verze a identita; nastavení, poslední balíček, další čas, příjemci, ENV příznak, verze formátu a katalog. dropboxConfigured bool? a lastSentAt DateTime? rozlišují neznámou podporu a poslední serverem uvedený čas.

**Výstup:** Datový objekt DonationStatus.

**Postup:** Uchovává pole; přímý konstruktor a JSON factory mají rozdílné přijímací podmínky.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** available/enabled a ENV příznak mohou mít fail-closed false, ostatní nové booleany zůstávají nullable. Prázdný seznam může znamenat nečitelný tvar. Objekt neověřuje skutečnou schránku, serverový scheduler, úplnost katalogu nebo doručení příjemci.

**Volající a návaznosti:** DonationApiClient.getStatus/disable, DarovaniCubit a počátek průvodce.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-233fa3f8961e210c"></a>

### `DonationStatus.new`

**ID:** `SYMBOL-233fa3f8961e210c` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:369–387`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationStatus({ required this.available, this.reasonCode, this.enabled = false, this.consentGranted, this.consentVersion, this.identityExists, this.donorIdShort, this.revocationCodeShown, this.settings = const DonationSettings(), this.lastPackage, this.nextDueAt, this.recipients = const [], this.recipientsOverriddenByEnv = false, this.formatVersion, this.catalog = const [], this.dropboxConfigured, this.lastSentAt, })
```

**Účel:** Vytvoří DonationStatus z již připravených hodnot.

**Vstupy:** Dostupnost a hlavní enabled bool; nullable důvod, souhlas, verze a identita; nastavení, poslední balíček, další čas, příjemci, ENV příznak, verze formátu a katalog. dropboxConfigured bool? a lastSentAt DateTime? rozlišují neznámou podporu a poslední serverem uvedený čas.

**Výstup:** Nová instance DonationStatus.

**Postup:** Přímé přiřazení argumentů. available je required; enabled a recipientsOverriddenByEnv false; settings prázdný objekt, seznamy const [], ostatní null.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** available/enabled a ENV příznak mohou mít fail-closed false, ostatní nové booleany zůstávají nullable. Prázdný seznam může znamenat nečitelný tvar. Objekt neověřuje skutečnou schránku, serverový scheduler, úplnost katalogu nebo doručení příjemci.

**Volající a návaznosti:** DonationStatus.fromJson; přímé syntetické konstrukce a volající v mobilu.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-6811a8c54304867d"></a>

### `DonationStatus.fromJson`

**ID:** `SYMBOL-6811a8c54304867d` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:389–430`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
factory DonationStatus.fromJson(dynamic raw)
```

**Účel:** Z odpovědi sestaví DonationStatus podle konkrétních polí a náhradních hodnot.

**Vstupy:** dynamic; Dostupnost a hlavní enabled bool; nullable důvod, souhlas, verze a identita; nastavení, poslední balíček, další čas, příjemci, ENV příznak, verze formátu a katalog. dropboxConfigured bool? a lastSentAt DateTime? rozlišují neznámou podporu a poslední serverem uvedený čas.

**Výstup:** Nová instance DonationStatus.

**Postup:** Raw převede _map. Načte settings a přes sVolbami doplní chybějící kontakt/e-mail/domácnost z kořene; přednost má čitelná nenull settings hodnota. available/enabled/ENV při nebool false, souhlas/identita nullable. Parsuje vnořený balíček, seznamy, dropbox_configured přes _bool a last_sent_at přes _date.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** available/enabled a ENV příznak mohou mít fail-closed false, ostatní nové booleany zůstávají nullable. Prázdný seznam může znamenat nečitelný tvar. Objekt neověřuje skutečnou schránku, serverový scheduler, úplnost katalogu nebo doručení příjemci.

**Volající a návaznosti:** DonationApiClient.getStatus/disable, DarovaniCubit a počátek průvodce.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-d83f8afc33cd10fd"></a>

### `DonationStatus.vychoziVyber`

**ID:** `SYMBOL-d83f8afc33cd10fd` · **Druh:** method · **Zdroj:** `mobile/lib/data/models/donation_models.dart:468–487`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Map<String, bool> vychoziVyber()
```

**Účel:** Sestaví pracovní přepínače jen pro položky dodaného katalogu.

**Vstupy:** catalog, settings.categories a dvě známé množiny kategorií.

**Výstup:** Nová Map<String,bool>.

**Postup:** Pro každou položku: povinná→true; jinak nenull uložená volba; jinak známá volitelná→false; jiná→defaultOn.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Nevkládá chybějící položky jádra. Uložená true volitelná volba se zachová; tvrzení vždy vypnuté platí jen pro nový výběr bez uložené hodnoty. Neznámé kategorie mohou převzít serverový default.

**Volající a návaznosti:** Inicializace průvodce a _ZmenaNastaveniPageState.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-517c0c84632d44fa"></a>

### `DonationStatus.vychoziInterval`

**ID:** `SYMBOL-517c0c84632d44fa` · **Druh:** getter · **Zdroj:** `mobile/lib/data/models/donation_models.dart:489–494`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
int get vychoziInterval
```

**Účel:** Vrátí povolený uložený interval, jinak aplikační náhradu kDonationDefaultInterval, tedy jeden den (do 5. 11. 2026 sedm dní).

**Vstupy:** settings.intervalDays a seznam 1, 7, 30.

**Výstup:** int v dnech.

**Postup:** Nenull člen seznamu vrátí, vše ostatní nahradí kDonationDefaultInterval.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Náhradní hodnota není údaj skutečného serverového plánu ani platnost údaje nextDueAt.

**Volající a návaznosti:** _ZmenaNastaveniPageState inicializuje uložený interval tímto getterem. Nový průvodce po GET používá vlastní fallback kDonationWizardInterval=1. Od RUN8 B8-M (5. 11. 2026) mají obě náhrady stejnou hodnotu jednoho dne, zůstávají ale dvě samostatné konstanty.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-e9da77387f31f3cd"></a>

### `DonationPreview`

**ID:** `SYMBOL-e9da77387f31f3cd` · **Druh:** class · **Zdroj:** `mobile/lib/data/models/donation_models.dart:497–531`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationPreview
```

**Účel:** Uchovává náhled navrženého exportu a doprovodné vysvětlení serveru.

**Vstupy:** counts Map<String,int>, periodFrom/periodTo String?, removed List\<String>, previewText String? a sampleWindowDays int?.

**Výstup:** Datový objekt DonationPreview.

**Postup:** Uchovává pole; přímý konstruktor a JSON factory mají rozdílné přijímací podmínky.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Nevyžaduje neprázdný či úplný náhled, hash, počty ani platné období. Samotný vytvořený objekt může otevřít další krok UI i bez očekávaného obsahu. Removed je sdělení odpovědi, ne důkaz dnešního exportního formátu.

**Volající a návaznosti:** DonationApiClient.preview a krok náhledu průvodce.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-4ebec6cd916923d8"></a>

### `DonationPreview.new`

**ID:** `SYMBOL-4ebec6cd916923d8` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:499–506`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationPreview({ this.counts = const {}, this.periodFrom, this.periodTo, this.removed = const [], this.previewText, this.sampleWindowDays, })
```

**Účel:** Vytvoří DonationPreview z již připravených hodnot.

**Vstupy:** counts Map<String,int>, periodFrom/periodTo String?, removed List\<String>, previewText String? a sampleWindowDays int?.

**Výstup:** Nová instance DonationPreview.

**Postup:** Přímé přiřazení argumentů. Počty const {}, removed const [], ostatní null.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Konstruktor neověřuje pravdivost serverových údajů a nedělá hluboké kopie předaných seznamů či map. Nevyžaduje neprázdný či úplný náhled, hash, počty ani platné období. Samotný vytvořený objekt může otevřít další krok UI i bez očekávaného obsahu. Removed je sdělení odpovědi, ne důkaz dnešního exportního formátu.

**Volající a návaznosti:** DonationPreview.fromJson; přímé syntetické konstrukce a volající v mobilu.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-07f35ef4cbe4d029"></a>

### `DonationPreview.fromJson`

**ID:** `SYMBOL-07f35ef4cbe4d029` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:508–523`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
factory DonationPreview.fromJson(dynamic raw)
```

**Účel:** Z odpovědi sestaví DonationPreview podle konkrétních polí a náhradních hodnot.

**Vstupy:** dynamic; counts Map<String,int>, periodFrom/periodTo String?, removed List\<String>, previewText String? a sampleWindowDays int?.

**Výstup:** Nová instance DonationPreview.

**Postup:** period převede _map, counts přes _counts, from/to přes _str. Removed přijme jen položky převoditelné _str. preview_text musí být String včetně prázdného; sample_window_days přes _int.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Nevyžaduje neprázdný či úplný náhled, hash, počty ani platné období. Samotný vytvořený objekt může otevřít další krok UI i bez očekávaného obsahu. Removed je sdělení odpovědi, ne důkaz dnešního exportního formátu.

**Volající a návaznosti:** DonationApiClient.preview a krok náhledu průvodce.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-7f4fb059414de9d2"></a>

### `DonationEnableResult`

**ID:** `SYMBOL-7f4fb059414de9d2` · **Druh:** class · **Zdroj:** `mobile/lib/data/models/donation_models.dart:533–562`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationEnableResult
```

**Účel:** Uchovává odpověď po pokusu zapnout darování a případný jednorázový odvolací kód.

**Vstupy:** enabled bool?, donorId a revocationCode String?, revocationCodeAlreadyShown bool a nextDueAt DateTime?.

**Výstup:** Datový objekt DonationEnableResult.

**Postup:** Uchovává pole; přímý konstruktor a JSON factory mají rozdílné přijímací podmínky.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Průvodce sám enabled==true nevyžaduje. Null kód může znamenat již ukázaný nebo chybějící údaj; ztracenou odpověď nelze tímto objektem obnovit.

**Volající a návaznosti:** DonationApiClient.enable a výsledek kroku souhlasu.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-eb26c9a6d12c8c81"></a>

### `DonationEnableResult.new`

**ID:** `SYMBOL-eb26c9a6d12c8c81` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:535–541`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationEnableResult({ this.enabled, this.donorId, this.revocationCode, this.revocationCodeAlreadyShown = false, this.nextDueAt, })
```

**Účel:** Vytvoří DonationEnableResult z již připravených hodnot.

**Vstupy:** enabled bool?, donorId a revocationCode String?, revocationCodeAlreadyShown bool a nextDueAt DateTime?.

**Výstup:** Nová instance DonationEnableResult.

**Postup:** Přímé přiřazení argumentů. Většina null; revocationCodeAlreadyShown false.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Konstruktor neověřuje pravdivost serverových údajů a nedělá hluboké kopie předaných seznamů či map. Průvodce sám enabled==true nevyžaduje. Null kód může znamenat již ukázaný nebo chybějící údaj; ztracenou odpověď nelze tímto objektem obnovit.

**Volající a návaznosti:** DonationEnableResult.fromJson; přímé syntetické konstrukce a volající v mobilu.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-ae6bd629faeaff43"></a>

### `DonationEnableResult.fromJson`

**ID:** `SYMBOL-ae6bd629faeaff43` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:543–553`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
factory DonationEnableResult.fromJson(dynamic raw)
```

**Účel:** Z odpovědi sestaví DonationEnableResult podle konkrétních polí a náhradních hodnot.

**Vstupy:** dynamic; enabled bool?, donorId a revocationCode String?, revocationCodeAlreadyShown bool a nextDueAt DateTime?.

**Výstup:** Nová instance DonationEnableResult.

**Postup:** Čte enabled přes _bool, donor_id/kód přes _str, čas přes _date; příznak již ukázaného kódu při chybějícím bool nahradí false.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Průvodce sám enabled==true nevyžaduje. Null kód může znamenat již ukázaný nebo chybějící údaj; ztracenou odpověď nelze tímto objektem obnovit.

**Volající a návaznosti:** DonationApiClient.enable a výsledek kroku souhlasu.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-e35f4a10936ccd03"></a>

### `DonationRevokeResult`

**ID:** `SYMBOL-e35f4a10936ccd03` · **Druh:** class · **Zdroj:** `mobile/lib/data/models/donation_models.dart:564–596`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationRevokeResult
```

**Účel:** Uchovává výsledek odvolání, počet odstraněných balíčků a cestu oznámení příjemci.

**Vstupy:** revoked bool?, deletedPackages int?, revocationPackage DonationPackage?, reasonCodeIfNull/donorId/revocationCode String?.

**Výstup:** Datový objekt DonationRevokeResult.

**Postup:** Uchovává pole; přímý konstruktor a JSON factory mají rozdílné přijímací podmínky.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Null počet není nula ani počet prokázaných fyzických výmazů všech kopií. Cubit vyhodnocuje úspěch podle absence výjimky, ne revoked==true. Chybějící balíček nezaručuje dostupný ruční kód; dnešní serverový kontrakt musí mít vlastní důkaz.

**Volající a návaznosti:** DonationApiClient.revoke, DarovaniCubit.odvolat, _OdvolanoDialog a nový předvýmazový helper uchovávající revokační výsledek.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-337e1f72a014a457"></a>

### `DonationRevokeResult.new`

**ID:** `SYMBOL-337e1f72a014a457` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:566–573`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationRevokeResult({ this.revoked, this.deletedPackages, this.revocationPackage, this.reasonCodeIfNull, this.donorId, this.revocationCode, })
```

**Účel:** Vytvoří DonationRevokeResult z již připravených hodnot.

**Vstupy:** revoked bool?, deletedPackages int?, revocationPackage DonationPackage?, reasonCodeIfNull/donorId/revocationCode String?.

**Výstup:** Nová instance DonationRevokeResult.

**Postup:** Přímé přiřazení argumentů. Všechna pole mají null.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Null počet není nula ani počet prokázaných fyzických výmazů všech kopií. Cubit vyhodnocuje úspěch podle absence výjimky, ne revoked==true. Chybějící balíček nezaručuje dostupný ruční kód; dnešní serverový kontrakt musí mít vlastní důkaz.

**Volající a návaznosti:** DonationApiClient.revoke, DarovaniCubit.odvolat, _OdvolanoDialog a nový předvýmazový helper uchovávající revokační výsledek.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-1ac8dc3d6662fe7b"></a>

### `DonationRevokeResult.fromJson`

**ID:** `SYMBOL-1ac8dc3d6662fe7b` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:575–586`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
factory DonationRevokeResult.fromJson(dynamic raw)
```

**Účel:** Z odpovědi sestaví DonationRevokeResult podle konkrétních polí a náhradních hodnot.

**Vstupy:** dynamic; revoked bool?, deletedPackages int?, revocationPackage DonationPackage?, reasonCodeIfNull/donorId/revocationCode String?.

**Výstup:** Nová instance DonationRevokeResult.

**Postup:** revoked přes _bool, počet přes _int, balíček jen z Map, zbylé texty přes _str.

**Vedlejší účinky:** Vytváří nebo čte pouze hodnoty v paměti. Nevolá síť, úložiště, databázi, alarmy ani výpočet dávky.

**Chyby a meze:** Null počet není nula ani počet prokázaných fyzických výmazů všech kopií. Cubit vyhodnocuje úspěch podle absence výjimky, ne revoked==true. Chybějící balíček nezaručuje dostupný ruční kód; dnešní serverový kontrakt musí mít vlastní důkaz.

**Volající a návaznosti:** DonationApiClient.revoke, DarovaniCubit.odvolat, _OdvolanoDialog a nový předvýmazový helper uchovávající revokační výsledek.

**Čas a souběh:** Synchronní převod bez čekání; výsledek popisuje jednu přijatou odpověď, nikoli živý stav serveru.
<a id="symbol-116102f6e2c85803"></a>

### `DonationApiClient`

**ID:** `SYMBOL-116102f6e2c85803` · **Druh:** class · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:5–231`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationApiClient
```

**Účel:** Převádí mobilní úkony darování na konkrétní HTTP operace a modely.

**Vstupy:** Předaný Dio se základní adresou, autentizací, interceptory a globálními timeouty.

**Výstup:** Klient s devíti pevnými kořeny cest včetně revocation/send a documents; dynamické package/id/send sestavuje nad packagesPath.

**Postup:** Každá metoda sestaví samostatný požadavek a parsuje odpověď. Vlastní timeouty má preview, download a obě send cesty; další požadavky přebírají nastavení předaného Dio. Revocation/send má nyní samostatný DonationRevocationSendResult, ne stejný DTO jako datový send.

**Vedlejší účinky:** Deleguje HTTP; sama nedělá ZIP, šifrování, serverový plánovač nebo zápis souboru do telefonu.

**Chyby a meze:** Sama neváže požadavek na zachycenou generaci účtu ani neověřuje všechny modelové invarianty. Serverová autorizace a stav prostředí mají vlastní kontrakt.

**Volající a návaznosti:** Registrace injection, DarovaniCubit, DarovaniPruvodcePage, dokumentová podstránka a předvýmazový helper. Mobilní komentář o backend>=1.47.0 není doklad nasazení.

**Čas a souběh:** Každá metoda je samostatná Future bez společné transakce nebo fronty.
<a id="symbol-7af039d706476c5b"></a>

### `DonationApiClient.new`

**ID:** `SYMBOL-7af039d706476c5b` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:20–20`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
DonationApiClient({required this.dio})
```

**Účel:** Převezme již vytvořený Dio pro mobilní cestu darování.

**Vstupy:** required dio Dio.

**Výstup:** Nový DonationApiClient.

**Postup:** Přímé přiřazení final pole.

**Vedlejší účinky:** Žádný HTTP nebo trvalý zápis v konstruktoru.

**Chyby a meze:** Neověřuje token, server, interceptory ani platnost základní adresy.

**Volající a návaznosti:** injection a syntetické adaptéry testů.

**Čas a souběh:** Synchronní konstrukce; nevytváří požadavek.
<a id="symbol-877ad80910e71ae0"></a>

### `DonationApiClient.getStatus`

**ID:** `SYMBOL-877ad80910e71ae0` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:46–49`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DonationStatus> getStatus()
```

**Účel:** Získá hlavní stav dostupnosti a nastavení darování.

**Vstupy:** Bez explicitních argumentů.

**Výstup:** Future\<DonationStatus>.

**Postup:** GET statusPath; r.data předá DonationStatus.fromJson.

**Vedlejší účinky:** Provede popsanou HTTP operaci přes sdílený Dio; její případné serverové zápisy jsou samostatné.

**Chyby a meze:** Dio a parsovací výjimky propagují. Výchozí false nebo prázdné pole modelu není nezávislé měření serveru.

**Volající a návaznosti:** DarovaniCubit.nacti, průvodcovo _nactiStav a zjistitOdvolaniPredVymazem s vlastním timeout wrapperem.

**Čas a souběh:** Čeká na jeden požadavek. Nemá vlastní retry, mutex ani zachycený účet přes pozdější await.
<a id="symbol-c0613c9de331cf8e"></a>

### `DonationApiClient.putSettings`

**ID:** `SYMBOL-c0613c9de331cf8e` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:51–76`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DonationSettings> putSettings({ required Map<String, bool> categories, required int intervalDays, bool? contactOptIn, String? contactEmail, bool? shareHousehold, })
```

**Účel:** Požádá o uložení kategorií, intervalu a případných známých kontaktních/domácnostních voleb.

**Vstupy:** required categories Map<String,bool> a intervalDays int; optional contactOptIn bool?, contactEmail String?, shareHousehold bool?.

**Výstup:** Future\<DonationSettings>.

**Postup:** PUT settingsPath vždy nese categories/interval_days. Nenull contactOptIn přidá contact_opt_in i contact_email: true→trim nullable vstup, false→null. share_household pošle jen při nenull parametru. Map odpověď převádí, jiný tvar nahrazuje prázdnou mapou.

**Vedlejší účinky:** Provede popsanou HTTP operaci přes sdílený Dio; její případné serverové zápisy jsou samostatné.

**Chyby a meze:** Nevynucuje známé kategorie, jádro, interval ani e-mail. contactEmail bez nenull contactOptIn se vůbec nepošle; explicitní false požádá o null e-mail, ale fyzické vymazání sám klient neprovádí. Neověří shodu vrácených nastavení s požadavkem.

**Volající a návaznosti:** DarovaniCubit.ulozitNastaveni a průvodcovo _zapnout po enable; dodatečný PUT má vlastní dílčí selhání.

**Čas a souběh:** Čeká na jeden požadavek. Nemá vlastní retry, mutex ani zachycený účet přes pozdější await.
<a id="symbol-f662692dd3e062d3"></a>

### `DonationApiClient.preview`

**ID:** `SYMBOL-f662692dd3e062d3` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:78–94`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DonationPreview> preview({ Map<String, bool>? categories, int? intervalDays, })
```

**Účel:** Požádá o náhled zvoleného daru bez jeho zapnutí.

**Vstupy:** Volitelné categories a intervalDays; null znamená vynechání klíče těla.

**Výstup:** Future\<DonationPreview>.

**Postup:** POST previewPath s přítomnými volbami, sendTimeout a receiveTimeout po 30 sekundách; parsuje r.data.

**Vedlejší účinky:** Provede popsanou HTTP operaci přes sdílený Dio; její případné serverové zápisy jsou samostatné.

**Chyby a meze:** Není zde vlastní zrušení staršího požadavku, kontrola kompletnosti náhledu nebo uložená vazba odpovědi na pozdější souhlas.

**Volající a návaznosti:** _DarovaniPruvodcePageState._nactiNahled.

**Čas a souběh:** Čeká na jeden požadavek. Nemá vlastní retry, mutex ani zachycený účet přes pozdější await.
<a id="symbol-a2b9bf821c099564"></a>

### `DonationApiClient.enable`

**ID:** `SYMBOL-a2b9bf821c099564` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:96–114`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DonationEnableResult> enable({ required Map<String, bool> categories, required int intervalDays, required String consentVersion, })
```

**Účel:** Požádá o zapnutí po předchozím udělení souhlasu.

**Vstupy:** required categories, intervalDays a consentVersion String.

**Výstup:** Future\<DonationEnableResult>.

**Postup:** POST enablePath s kategoriemi, interval_days, adult_and_own_data true a consent_version.

**Vedlejší účinky:** Provede popsanou HTTP operaci přes sdílený Dio; její případné serverové zápisy jsou samostatné.

**Chyby a meze:** Klient sám nečte checkboxy, věk, vlastnictví dat ani verzi zobrazeného textu. Vždy posílá true; ochrana aktuální cesty je ve volajícím a na serveru. Selhání nemá rollback dřívějšího grant.

**Volající a návaznosti:** _DarovaniPruvodcePageState._zapnout po ConsentsRepository.grant.

**Čas a souběh:** Čeká na jeden požadavek. Nemá vlastní retry, mutex ani zachycený účet přes pozdější await.
<a id="symbol-72491a92f9d6c884"></a>

### `DonationApiClient.disable`

**ID:** `SYMBOL-72491a92f9d6c884` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:116–120`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DonationStatus> disable()
```

**Účel:** Požádá o pozastavení darování přes samostatnou disable cestu. Serverové zastavení přípravy/odesílání má vlastní kontrakt.

**Vstupy:** Bez explicitních argumentů.

**Výstup:** Future\<DonationStatus>.

**Postup:** POST disablePath bez vlastního těla a parsování hlavního stavu.

**Vedlejší účinky:** Provede popsanou HTTP operaci přes sdílený Dio; její případné serverové zápisy jsou samostatné.

**Chyby a meze:** Jde o pauzu, nikoli revoke, smazání souhlasu nebo odeslaných kopií. Výjimku neposouvá do důvodu sama tato metoda.

**Volající a návaznosti:** DarovaniCubit.pozastavit.

**Čas a souběh:** Čeká na jeden požadavek. Nemá vlastní retry, mutex ani zachycený účet přes pozdější await.
<a id="symbol-a9ccdaa6e9d68a88"></a>

### `DonationApiClient.buildPackage`

**ID:** `SYMBOL-a9ccdaa6e9d68a88` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:122–129`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DonationPackage> buildPackage()
```

**Účel:** Požádá o přípravu nového balíčku a vrátí jeho serverový záznam.

**Vstupy:** Bez explicitních argumentů.

**Výstup:** Future\<DonationPackage>.

**Postup:** POST packagesPath; Map odpověď převede na typovanou mapu, jiný tvar na prázdnou, poté DonationPackage.fromJson.

**Vedlejší účinky:** Provede popsanou HTTP operaci přes sdílený Dio; její případné serverové zápisy jsou samostatné.

**Chyby a meze:** Úspěšné vrácení nečeká na dokončený ready soubor. Klient nekontroluje konkrétní status ani 202; malformed odpověď může dát model bez ID.

**Volající a návaznosti:** DarovaniCubit.vytvoritTed a průvodcovo _vytvoritHned.

**Čas a souběh:** Čeká na jeden požadavek. Nemá vlastní retry, mutex ani zachycený účet přes pozdější await.
<a id="symbol-2dec83b9bb45d2e6"></a>

### `DonationApiClient.listPackages`

**ID:** `SYMBOL-2dec83b9bb45d2e6` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:131–143`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<List<DonationPackage>> listPackages()
```

**Účel:** Načte přehled serverových balíčků.

**Vstupy:** Bez explicitních argumentů.

**Výstup:** Future<List\<DonationPackage>>.

**Postup:** GET packagesPath; přijme přímo List nebo Map s List packages. Jiný tvar dává []. Map položky parsuje, jiné vynechá.

**Vedlejší účinky:** Provede popsanou HTTP operaci přes sdílený Dio; její případné serverové zápisy jsou samostatné.

**Chyby a meze:** Neposkytuje stránkování nebo validaci ID; prázdný výsledek neodlišuje chybějící tvar od skutečného prázdného seznamu.

**Volající a návaznosti:** DarovaniCubit.nacti a zjistitOdvolaniPredVymazem, když status nehlásí aktivní/dřívější darování.

**Čas a souběh:** Čeká na jeden požadavek. Nemá vlastní retry, mutex ani zachycený účet přes pozdější await.
<a id="symbol-e0f59ff1e6b77b5e"></a>

### `DonationApiClient.packagePreview`

**ID:** `SYMBOL-e0f59ff1e6b77b5e` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:145–153`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<String> packagePreview(int id)
```

**Účel:** Načte uložený textový náhled konkrétního balíčku.

**Vstupy:** id int; bez lokální kontroly kladnosti.

**Výstup:** Future\<String>.

**Postup:** GET packagesPath/id/preview s ResponseType.plain. String vrátí, jiný nenull převede toString, null na prázdno.

**Vedlejší účinky:** Provede popsanou HTTP operaci přes sdílený Dio; její případné serverové zápisy jsou samostatné.

**Chyby a meze:** Ready ani druh balíčku neověřuje. Odvolací zpráva nemá samostatný preview soubor; běžné UI pro ni tuto akci nenabízí.

**Volající a návaznosti:** DarovaniCubit.nahledBalicku a _BalicekKarta._nahled.

**Čas a souběh:** Čeká na jeden požadavek. Nemá vlastní retry, mutex ani zachycený účet přes pozdější await.
<a id="symbol-83b34e59bc52d172"></a>

### `DonationApiClient.downloadPackage`

**ID:** `SYMBOL-83b34e59bc52d172` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:155–172`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DonationFile> downloadPackage(DonationPackage p)
```

**Účel:** Stáhne bajty balíčku a navrhne bezpečně zpracovaný název pro další místní zápis.

**Vstupy:** DonationPackage p; běžný cubit předem odmítá null ID.

**Výstup:** Future\<DonationFile>.

**Postup:** GET packagesPath/p.id/download jako bytes s receiveTimeout tři minuty. Null data nahradí []; název z Content-Disposition, jinak donationId balíčku nebo balicek-ID a přípona dle jeOdvolani.

**Vedlejší účinky:** Provede popsanou HTTP operaci přes sdílený Dio; její případné serverové zápisy jsou samostatné.

**Chyby a meze:** Neověřuje délku, limit 25 MB, SHA ani kryptografickou správnost bajtů. Přímé volání s null ID sestaví textovou cestu obsahující null. Serverové downloaded_at může vzniknout dříve než místní zápis nebo sdílení.

**Volající a návaznosti:** DarovaniCubit.stahnoutASdilet.

**Čas a souběh:** Čeká na jeden požadavek. Nemá vlastní retry, mutex ani zachycený účet přes pozdější await.
<a id="symbol-7df4fc5fed826bd8"></a>

### `DonationApiClient.deletePackage`

**ID:** `SYMBOL-7df4fc5fed826bd8` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:174–176`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<void> deletePackage(int id)
```

**Účel:** Požádá o smazání balíčku na serveru.

**Vstupy:** id int.

**Výstup:** Future\<void>.

**Postup:** Await DELETE packagesPath/id.

**Vedlejší účinky:** Provede popsanou HTTP operaci přes sdílený Dio; její případné serverové zápisy jsou samostatné.

**Chyby a meze:** Neověřuje status a kladnost ID a nemaže již stažený místní soubor ani kopie příjemců.

**Volající a návaznosti:** DarovaniCubit.smazatBalicek po potvrzení UI.

**Čas a souběh:** Čeká na jeden požadavek. Nemá vlastní retry, mutex ani zachycený účet přes pozdější await.
<a id="symbol-58de16161cc1044c"></a>

### `DonationApiClient.revoke`

**ID:** `SYMBOL-58de16161cc1044c` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:178–185`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DonationRevokeResult> revoke()
```

**Účel:** Požádá o odvolání darování výslovným potvrzením.

**Vstupy:** Bez explicitních argumentů.

**Výstup:** Future\<DonationRevokeResult>.

**Postup:** POST revokePath s confirm true a parsování odpovědi.

**Vedlejší účinky:** Provede popsanou HTTP operaci přes sdílený Dio; její případné serverové zápisy jsou samostatné.

**Chyby a meze:** Klient sám neukazuje potvrzovací dialog; běžný UI caller jej předřazuje. Odvolání nesmí být zaměněno s pauzou nebo automatickým odesláním zprávy příjemci.

**Volající a návaznosti:** DarovaniCubit.odvolat; běžný potvrzovací dialog a předvýmazový helper jej volají různými posloupnostmi.

**Čas a souběh:** Čeká na jeden požadavek. Nemá vlastní retry, mutex ani zachycený účet přes pozdější await.
<a id="symbol-7c11009e0941ebcb"></a>

### `DonationApiClient.fileNameFrom`

**ID:** `SYMBOL-7c11009e0941ebcb` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:218–230`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
static String fileNameFrom(String? disposition, {required String fallback})
```

**Účel:** Vybere název hlavičky nebo náhradní název a omezí jeho znaky pro místní soubor.

**Vstupy:** disposition String? a required fallback String.

**Výstup:** String.

**Postup:** V hlavičce hledá první filename regexem, trimuje a sanitizuje. Nenull neprázdný výsledek odlišný od . a .. vrátí. Jinak sanitizuje fallback.

**Vedlejší účinky:** Vytvoří text; skutečný soubor zapisuje až cubit.

**Chyby a meze:** Neumí obecné filename* ani všechny varianty hlavičky. Výsledný fallback se znovu nekontroluje na prázdný text ani na hodnoty `.` a `..`; helper také nezajišťuje jedinečnost názvu.

**Volající a návaznosti:** DonationApiClient.downloadPackage.

**Čas a souběh:** Synchronní textová operace bez přístupu na disk.
<a id="symbol-0d430340d87a5bc1"></a>

### `DonationApiClient.fileNameFrom.sanitize`

**ID:** `SYMBOL-0d430340d87a5bc1` · **Druh:** function · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:220–220`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
String sanitize(String s)
```

**Účel:** Nahradí nepovolené znaky názvu podtržítkem.

**Vstupy:** String s; bez jednotky.

**Výstup:** String po replaceAll.

**Postup:** Regex [^\w.\-] nahradí znak za _.

**Vedlejší účinky:** Žádná persistence nebo sdílení.

**Chyby a meze:** Neodstraní samotné tečky, neověřuje délku, prázdnost nebo kolizi souboru; kontroly jsou v nadřazeném helperu jen pro větev hlavičky.

**Volající a návaznosti:** Dvě větve fileNameFrom.

**Čas a souběh:** Synchronní lokální helper, bez filesystemu.
<a id="symbol-254fa15f50303702"></a>

### `DonationFile`

**ID:** `SYMBOL-254fa15f50303702` · **Druh:** class · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:233–239`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationFile
```

**Účel:** Nese stažené bajty a název mezi HTTP klientem a místním zápisem.

**Vstupy:** bytes List\<int> a fileName String.

**Výstup:** Datový objekt DonationFile.

**Postup:** Uchová dvě final reference.

**Vedlejší účinky:** Samotný objekt neukládá soubor ani jej neodesílá.

**Chyby a meze:** Final nepředstavuje hlubokou neměnnost seznamu; nezaručuje obsah, délku, hash nebo šifrování.

**Volající a návaznosti:** downloadPackage; DarovaniCubit.stahnoutASdilet.

**Čas a souběh:** Synchronní přenos jedné odpovědi.
<a id="symbol-3bd8ac4d00de4c0b"></a>

### `DonationFile.new`

**ID:** `SYMBOL-3bd8ac4d00de4c0b` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:235–235`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationFile({required this.bytes, required this.fileName})
```

**Účel:** Vytvoří přenosový objekt z již získaných bajtů a názvu.

**Vstupy:** Obě pole required.

**Výstup:** Konstantně konstruovatelný DonationFile.

**Postup:** Přímé přiřazení bez kopie bytes.

**Vedlejší účinky:** Žádný I/O účinek.

**Chyby a meze:** Nevynucuje neprázdné bajty nebo platný název.

**Volající a návaznosti:** DonationApiClient.downloadPackage a syntetické testy.

**Čas a souběh:** Synchronní konstrukce.
<a id="symbol-151a55edb3e4c100"></a>

### `DonationApiChyba`

**ID:** `SYMBOL-151a55edb3e4c100` · **Druh:** class · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:241–304`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationApiChyba
```

**Účel:** Nese od sebe oddělený HTTP status, kód chyby a konkrétní důvod.

**Vstupy:** statusCode int?, code String?, reasonCode String?.

**Výstup:** Objekt pro pozdější volbu lidského vysvětlení.

**Postup:** Factory z získá dostupné části; kodDuvodu provede samostatné pořadí výběru.

**Vedlejší účinky:** Pouze čtení chyby v paměti; žádné logování kódu odvolání.

**Chyby a meze:** Ztrácí nepodporované tvary odpovědi a nevydává obecnou výjimku za známý serverový důvod.

**Volající a návaznosti:** DarovaniCubit, hlavní stránka/průvodce, dokumentová stránka a nový předvýmazový helper.

**Čas a souběh:** Snímek jedné chyby, bez retry nebo živého spojení.
<a id="symbol-898833cfa37120f1"></a>

### `DonationApiChyba.new`

**ID:** `SYMBOL-898833cfa37120f1` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:247–247`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationApiChyba({this.statusCode, this.code, this.reasonCode})
```

**Účel:** Přímo sestaví neúplný nebo známý popis chyby.

**Vstupy:** Všechna tři pole nullable s default null.

**Výstup:** Konstantně konstruovatelný DonationApiChyba.

**Postup:** Přiřadí poskytnuté hodnoty.

**Vedlejší účinky:** Žádný I/O účinek.

**Chyby a meze:** Neověřuje vztah HTTP a důvodu; null není důkaz bezchybného výsledku.

**Volající a návaznosti:** Factory z a syntetické konstrukce.

**Čas a souběh:** Synchronní.
<a id="symbol-97b605769c18c21e"></a>

### `DonationApiChyba.z`

**ID:** `SYMBOL-97b605769c18c21e` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:249–274`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
factory DonationApiChyba.z(Object error)
```

**Účel:** Z výjimky Dio vybere status a podporované kódy, u spojení vytvoří samostatný důvod.

**Vstupy:** Object error.

**Výstup:** DonationApiChyba.

**Postup:** Jiná výjimka→prázdný objekt. Dio bez response→code spojeni. V Map data zkouší postupně error, detail, kořen. U Map první nenull code/kod a reason_code; prostý text přijme jako code jen regexem malých písmen a podtržítek.

**Vedlejší účinky:** Žádná nová síť, zápis nebo logování obsahu chyby.

**Chyby a meze:** Neparsuje obecný text HTTP, seznam detailů ani holý řetězec mimo Map data. _s neprovádí trim. První vhodný code a reason mohou pocházet z různých obálek.

**Volající a návaznosti:** Catch větve cubitu/průvodce, dokumentové _stahni a předvýmazové akce; tato factory jen čte podporované tvary chyby.

**Čas a souběh:** Synchronně po skončeném pokusu; nelze z toho odvodit, které serverové kroky před chybou proběhly.
<a id="symbol-4d5bb712c51719df"></a>

### `DonationApiChyba._s`

**ID:** `SYMBOL-4d5bb712c51719df` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:276–276`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
static String? _s(dynamic v)
```

**Účel:** Přijme pouze neprázdný text kódu chyby.

**Vstupy:** dynamic v.

**Výstup:** String nebo null.

**Postup:** v is String a v.isNotEmpty; jinak null.

**Vedlejší účinky:** Bez I/O nebo změny původního vstupu.

**Chyby a meze:** Samotné mezery přijme, nevaliduje seznam známých kódů.

**Volající a návaznosti:** DonationApiChyba.z.

**Čas a souběh:** Synchronní čistý helper.
<a id="symbol-700dcda445069a87"></a>

### `DonationApiChyba.nenalezeno`

**ID:** `SYMBOL-700dcda445069a87` · **Druh:** getter · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:282–282`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool get nenalezeno
```

**Účel:** Rozpozná přesný HTTP status 404.

**Vstupy:** Vlastní statusCode int?.

**Výstup:** bool.

**Postup:** Rovnost statusCode == 404.

**Vedlejší účinky:** Bez vedlejšího zápisu.

**Chyby a meze:** Nerozlišuje příčinu 404. Jen speciální caller stavu ji následně vykládá jako nepodporovaný server.

**Volající a návaznosti:** kodDuvodu.

**Čas a souběh:** Synchronní.
<a id="symbol-d59a92e3cbd85731"></a>

### `DonationApiChyba.kodDuvodu`

**ID:** `SYMBOL-d59a92e3cbd85731` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:284–303`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
String kodDuvodu({bool proStav = false, bool noveRozhrani = false})
```

**Účel:** Vybere konkrétní kód, který se zobrazí prostřednictvím textDuvodu.

**Vstupy:** proStav=false, noveRozhrani=false; statusCode, reasonCode a code.

**Výstup:** String, nejhůře nevime.

**Postup:** proStav+404 má první přednost→server_unsupported. Poté nové rozhraní+404/405 bez code i reasonCode→server_unsupported. Jinak reasonCode, potom code kromě donation_unavailable, jinak nevime.

**Vedlejší účinky:** Pouze textový výsledek pro UI.

**Chyby a meze:** Jde o klientskou kompatibilitní klasifikaci, nikoli odečet serverové verze. U nové cesty rozpoznaný strojový kód nepřepíše na unsupported; u proStav+404 ale první větev platí bez ohledu na kódy.

**Volající a návaznosti:** DarovaniCubit._akce/nacti, průvodce, dokumentové _stahni a chyby nového předvýmazového toku.

**Čas a souběh:** Synchronní výběr bez retry a bez změny příčiny.
<a id="symbol-890748d51f73245a"></a>

### `DonationSettings.sVolbami`

**ID:** `SYMBOL-890748d51f73245a` · **Druh:** method · **Zdroj:** `mobile/lib/data/models/donation_models.dart:268–283`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
DonationSettings sVolbami({ bool? contactOptIn, String? contactEmail, bool? shareHousehold, })
```

**Účel:** Vytvoří kopii nastavení s nenull doplněním tří volitelných údajů.

**Vstupy:** Nullable contactOptIn/contactEmail/shareHousehold a dosavadní pole objektu.

**Výstup:** Nový DonationSettings se stejnou referencí categories.

**Postup:** Přenese běžná pole; každou novou volbu vybere argument ?? dosavadní hodnota.

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Null není příkaz vyčistit pole; explicitní false boolean se zachová. Nekontroluje e-mail a nekopíruje categories do hloubky.

**Volající a návaznosti:** DonationStatus.fromJson při kompatibilním doplnění kořenových hodnot.

**Čas a souběh:** Synchronní kopie hodnot, bez serverového nebo preference zápisu.

<a id="symbol-55e8b4a04ca44b48"></a>

### `jePlatnyEmail`

**ID:** `SYMBOL-55e8b4a04ca44b48` · **Druh:** function · **Zdroj:** `mobile/lib/data/models/donation_models.dart:286–288`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool jePlatnyEmail(String s)
```

**Účel:** Provede jednoduchou lokální kontrolu tvaru kontaktní adresy.

**Vstupy:** String s po trim; nejde o zdravotní jednotku.

**Výstup:** bool.

**Postup:** RegExp vyžaduje části bez @ a whitespace, jedno @ a tečku s alespoň dvěma dalšími znaky.

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Není úplná e-mailová standardová validace, kontrola délky, vlastnictví ani doručitelnosti.

**Volající a návaznosti:** KontaktVolby.emailOk a jeho build pro chybu prázdné/nevyhovující adresy.

**Čas a souběh:** Synchronní test aktuálního textu; neodesílá ověřovací zprávu.

<a id="symbol-135f3691346f96dc"></a>

### `DonationPackage.jeOdeslan`

**ID:** `SYMBOL-135f3691346f96dc` · **Druh:** getter · **Zdroj:** `mobile/lib/data/models/donation_models.dart:361–361`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool get jeOdeslan
```

**Účel:** Rozpozná modelovou značku odeslání podle času nebo přesného stavu.

**Vstupy:** Vlastní sentAt DateTime? a status String?.

**Výstup:** bool.

**Postup:** Vrátí sentAt != null || status == sent.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Neověřuje přijetí/import u příjemce. I nečitelný či chybějící sent_at může dát true při přesném status sent; samotný budoucí nenull čas také vyhoví.

**Volající a návaznosti:** _BalicekKarta.build při podmínce Odeslat teď. Předvýmazový výběr čte sentAt přímo a tento getter nepoužívá.

**Čas a souběh:** Snímek jedné odpovědi, bez serverového dotazu nebo časového hodnocení.

<a id="symbol-9da135d91c28d3ae"></a>

### `DonationPackage.jeKeStazeni`

**ID:** `SYMBOL-9da135d91c28d3ae` · **Druh:** getter · **Zdroj:** `mobile/lib/data/models/donation_models.dart:363–364`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool get jeKeStazeni
```

**Účel:** Rozliší modelový stav, ve kterém karta může nabídnout stažení či sdílení.

**Vstupy:** Vlastní nullable String status.

**Výstup:** bool.

**Postup:** Vrátí status == ready || status == sent; přesné porovnání textu.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Neověří existenci, čitelnost, velikost nebo hash souboru; ani oprávnění či skutečný příjem. Ostatní/null stavy vrátí false. V připnutém serverovém routeru však download i preview vyžadují ready a stav sent odmítnou HTTP 410; true tohoto getteru tedy není potvrzení dostupného serverového souboru.

**Volající a návaznosti:** _BalicekKarta.build pro Sdílet a pro náhled nerevokačního balíčku.

**Čas a souběh:** Synchronní getter nad jedním snímkem, bez serverového dotazu nebo čekání.

<a id="symbol-37bc6f18f4116c0f"></a>

### `DonationStatus.odesilaAutomaticky`

**ID:** `SYMBOL-37bc6f18f4116c0f` · **Druh:** getter · **Zdroj:** `mobile/lib/data/models/donation_models.dart:460–462`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool get odesilaAutomaticky
```

**Účel:** Odvodí mobilní indikátor automatického odesílání z přijatých příznaků.

**Vstupy:** available, enabled a dropboxConfigured bool?.

**Výstup:** bool.

**Postup:** available && enabled && (dropboxConfigured ?? false).

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Neověřuje souhlas, plánovač, denní frekvenci, dostupnost schránky ani skutečné doručení. Název getteru není provozní důkaz.

**Volající a návaznosti:** _Obsah.build pro text automatického odesílání; zdrojový modelový test.

**Čas a souběh:** Čistý synchronní výraz nad poslední odpovědí, bez živé kontroly serveru.

<a id="symbol-193b12e71fd2c6f5"></a>

### `DonationStatus.maDarovani`

**ID:** `SYMBOL-193b12e71fd2c6f5` · **Druh:** getter · **Zdroj:** `mobile/lib/data/models/donation_models.dart:464–466`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool get maDarovani
```

**Účel:** Rozhodne, zda má předvýmazový tok nabídnout odvolání podle známek darování.

**Vstupy:** enabled bool a identityExists/consentGranted bool?.

**Výstup:** bool.

**Postup:** enabled || (identityExists ?? false) || (consentGranted ?? false).

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** available se nekontroluje; false není důkaz, že neexistuje neodeslaný revokační balíček. Následný helper proto může číst seznam balíčků.

**Volající a návaznosti:** zjistitOdvolaniPredVymazem; hlavní stránka má obdobný vlastní výraz, ne volání tohoto getteru.

**Čas a souběh:** Snímek odpovědi před výmazem; sám darování neodvolává.

<a id="symbol-7449f3779814de70"></a>

### `DonationSendResult`

**ID:** `SYMBOL-7449f3779814de70` · **Druh:** class · **Zdroj:** `mobile/lib/data/models/donation_models.dart:598–617`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationSendResult
```

**Účel:** Nese samostatnou odpověď o send požadavku.

**Vstupy:** status String? a sentAt DateTime?.

**Výstup:** Datový objekt DonationSendResult.

**Postup:** Uchová dva údaje a poskytne přesnou větev uzDrive.

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Přímé vytvoření ani tolerantní factory nevyžaduje status sent nebo čas. Existence objektu není doklad doručení výzkumníkovi.

**Volající a návaznosti:** DonationApiClient.sendPackage; DonationRevocationSendResult.fromJson pro mapové revocation nebo kompatibilní plochou odpověď; textOdeslani a textOdeslaniOdvolani.

**Čas a souběh:** Jeden neobnovovaný snímek odpovědi, final reference bez čekání.

<a id="symbol-c595c3a3ebe2c59f"></a>

### `DonationSendResult.new`

**ID:** `SYMBOL-c595c3a3ebe2c59f` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:602–602`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationSendResult({this.status, this.sentAt})
```

**Účel:** Vytvoří send výsledek z již připravených údajů.

**Vstupy:** Nepovinné status:String? a sentAt:DateTime?, oba default null.

**Výstup:** Nový DonationSendResult.

**Postup:** Přiřadí parametry do final polí.

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Povoluje prázdný či libovolný status i chybějící čas; neposuzuje úspěch serveru.

**Volající a návaznosti:** DonationSendResult.fromJson a syntetické konstrukce testů.

**Čas a souběh:** Synchronní konstrukce; nezahajuje HTTP.

<a id="symbol-e099aec2bc48157b"></a>

### `DonationSendResult.fromJson`

**ID:** `SYMBOL-e099aec2bc48157b` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:604–610`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
factory DonationSendResult.fromJson(dynamic raw)
```

**Účel:** Tolerantně přečte send odpověď do dvou polí.

**Vstupy:** dynamic raw; očekávané status a sent_at.

**Výstup:** DonationSendResult i při chybějícím nebo ne-map vstupu.

**Postup:** _map(raw), status přes _str, sent_at přes _date, přímý konstruktor.

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Neznámý status nevyhodí chybu; číslo může _str převést na text. Neověří vazbu času na status ani konkrétní odeslaný balíček.

**Volající a návaznosti:** DonationApiClient.sendPackage a DonationRevocationSendResult.fromJson; sendRevocation nyní přímo používá jinou vnější factory.

**Čas a souběh:** Synchronní parsování jediné dokončené odpovědi.

<a id="symbol-ab43bb0b810276ec"></a>

### `DonationSendResult.uzDrive`

**ID:** `SYMBOL-ab43bb0b810276ec` · **Druh:** getter · **Zdroj:** `mobile/lib/data/models/donation_models.dart:616–616`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool get uzDrive
```

**Účel:** Rozpozná přesný idempotentní výsledek already_sent.

**Vstupy:** Vlastní status:String?.

**Výstup:** bool.

**Postup:** Vrátí status == already_sent.

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Null, sent a libovolná jiná hodnota vrací false. False samo neznamená úspěšné nové odeslání.

**Volající a návaznosti:** textOdeslani pro datový balíček a textOdeslaniOdvolani pro vnořenou zprávu.

**Čas a souběh:** Synchronní rozlišení popisku, bez dalšího síťového ověření.

<a id="symbol-26122efee6aa8a06"></a>

### `DonationRevocationSendResult`

**ID:** `SYMBOL-26122efee6aa8a06` · **Druh:** class · **Zdroj:** `mobile/lib/data/models/donation_models.dart:619–664`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationRevocationSendResult
```

**Účel:** Nese odděleně výsledek odeslání odvolací zprávy a tři serverem uvedené počty úklidu schránky.

**Vstupy:** revocation DonationSendResult?, reasonCodeIfNull String?, dropsDeleted/dropsNotFound/dropsFailed int?.

**Výstup:** Datový objekt DonationRevocationSendResult.

**Postup:** Uchová pět údajů; fromJson rozliší vnořený i starší plochý tvar. Gettery sledují přítomnost zprávy a alespoň jednoho počtu.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Objekt může existovat bez zprávy i bez všech počtů. Přítomná zpráva sama neověřuje status sent nebo přijetí příjemcem; počty nejsou místně prověřené výmazy.

**Volající a návaznosti:** DonationApiClient.sendRevocation, DarovaniCubit.odeslatOdvolani, textOdeslaniOdvolani a _odeslat předvýmazového helperu.

**Čas a souběh:** Final pole jsou snímkem jedné odpovědi, bez průběžné synchronizace.

<a id="symbol-5f1920da1c25a246"></a>

### `DonationRevocationSendResult.new`

**ID:** `SYMBOL-5f1920da1c25a246` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:625–631`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationRevocationSendResult({ this.revocation, this.reasonCodeIfNull, this.dropsDeleted, this.dropsNotFound, this.dropsFailed, })
```

**Účel:** Vytvoří výsledek revokačního odeslání z připravených hodnot.

**Vstupy:** Pět nepovinných pojmenovaných parametrů: DonationSendResult? revocation, String? reasonCodeIfNull a tři int? počty; všechny default null.

**Výstup:** Nový DonationRevocationSendResult.

**Postup:** Přiřadí parametry přímo do pěti final polí.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Nevynucuje vzájemnou vazbu důvodu/zprávy, nezápornost počtů ani stav vnořené zprávy. Nula je skutečný předaný počet, nikoli náhrada za null.

**Volající a návaznosti:** DonationRevocationSendResult.fromJson a případné přímé syntetické konstrukce.

**Čas a souběh:** Synchronní konstrukce bez await; nemění existující odpověď.

<a id="symbol-e773ad964d096e53"></a>

### `DonationRevocationSendResult.fromJson`

**ID:** `SYMBOL-e773ad964d096e53` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:633–652`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
factory DonationRevocationSendResult.fromJson(dynamic raw)
```

**Účel:** Tolerantně rozliší vnořenou revokační odpověď a starší plochý send výsledek.

**Vstupy:** dynamic raw; klíče revocation, reason_code_if_null, drops_deleted, drops_not_found, drops_failed a případný kořenový status.

**Výstup:** DonationRevocationSendResult i při ne-map vstupu.

**Postup:** _map(raw). Je-li revocation Map, parsuje ji DonationSendResult.fromJson; jinak přítomný klíč revocation dá null. Teprve bez tohoto klíče a při nenull _str(status) parsuje celý kořen. Důvod čte _str, tři počty _int a zavolá konstruktor.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Explicitní revocation:null brání flat fallback i při kořenovém status sent. Prázdná mapa revocation vytvoří nenull DTO. Číselný či whitespace status může splnit _str; _int nad NaN/nekonečnem nemá vlastní ochranu round. Chybějící počet zůstává null.

**Volající a návaznosti:** DonationApiClient.sendRevocation. Callee _map, _str, _int a DonationSendResult.fromJson.

**Čas a souběh:** Synchronní parsování jedné dokončené odpovědi; neověřuje další stav serveru.

<a id="symbol-7796756e255b3fde"></a>

### `DonationRevocationSendResult.odeslano`

**ID:** `SYMBOL-7796756e255b3fde` · **Druh:** getter · **Zdroj:** `mobile/lib/data/models/donation_models.dart:661–661`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool get odeslano
```

**Účel:** Rozliší, zda odpověď obsahuje nenull objekt revokační zprávy.

**Vstupy:** Vlastní revocation DonationSendResult?.

**Výstup:** bool.

**Postup:** Vrátí revocation != null.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Nekontroluje revocation.status, sentAt ani doručení. Také mapa revocation:{} po factory vyhoví. Je to modelový příznak, nikoli nezávislé potvrzení přepravy.

**Volající a návaznosti:** _odeslat předvýmazového helperu vedle v.jeOk a nenull hodnoty.

**Čas a souběh:** Synchronní getter bez sítě, časovače a obnovy.

<a id="symbol-c9148c2316818175"></a>

### `DonationRevocationSendResult.maPocty`

**ID:** `SYMBOL-c9148c2316818175` · **Druh:** getter · **Zdroj:** `mobile/lib/data/models/donation_models.dart:662–663`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool get maPocty
```

**Účel:** Ověří, zda odpověď dodala alespoň jeden čitelný počet pro textový přehled.

**Vstupy:** Vlastní dropsDeleted, dropsNotFound a dropsFailed, každý int?.

**Výstup:** bool.

**Postup:** Vrátí OR tří porovnání s null.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Nula i záporné parsovatelné číslo znamenají true. Ostatní dva počty mohou zůstat neznámé; nepřevádí je na nulu a nesčítá je.

**Volající a návaznosti:** textOdeslaniOdvolani; v textu nahradí chybějící dílčí číslo otazníkem.

**Čas a souběh:** Synchronní getter nad jedním objektem, bez opakovaného načtení.

<a id="symbol-ae5eda9670cace92"></a>

### `DonationDocument`

**ID:** `SYMBOL-ae5eda9670cace92` · **Druh:** class · **Zdroj:** `mobile/lib/data/models/donation_models.dart:666–685`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationDocument
```

**Účel:** Nese obsah jednoho dokumentu nabízeného serverem.

**Vstupy:** id, title a bodyMarkdown:String.

**Výstup:** Datový objekt DonationDocument.

**Postup:** Uchovává tři final texty; předání rendereru provádí jiný widget.

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Neověřuje právní obsah, jazyk, jedinečnost id ani úplnost Markdownu.

**Volající a návaznosti:** DonationDocuments.documents a DarovaniDokumentyPage ExpansionTile.

**Čas a souběh:** Snímek dokumentu při načtení; žádný automatický refresh.

<a id="symbol-ebc3793c1994c61d"></a>

### `DonationDocument.new`

**ID:** `SYMBOL-ebc3793c1994c61d` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:668–672`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationDocument({ required this.id, required this.title, required this.bodyMarkdown, })
```

**Účel:** Vytvoří položku dokumentu ze tří připravených textů.

**Vstupy:** required id:String, title:String a bodyMarkdown:String.

**Výstup:** Nový DonationDocument.

**Postup:** Přiřadí všechny tři povinné argumenty.

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Required neznamená neprázdný; přímý konstruktor prázdné řetězce neodmítá.

**Volající a návaznosti:** DonationDocument.fromJson a syntetický dokumentový test.

**Čas a souběh:** Synchronní konstrukce bez načítání souboru nebo schválení textu.

<a id="symbol-b18edb2ff94ca7ed"></a>

### `DonationDocument.fromJson`

**ID:** `SYMBOL-b18edb2ff94ca7ed` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:674–680`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
factory DonationDocument.fromJson(Map<String, dynamic> j)
```

**Účel:** Přečte identitu, titul a text jedné JSON položky dokumentu.

**Vstupy:** Map<String,dynamic> s id/title/body_markdown.

**Výstup:** DonationDocument s případnými náhradami ?.

**Postup:** id přes _str nebo ?, title přes _str(title) nebo _str(id) nebo ?; body_markdown jen při String, jinak prázdno.

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Ne-map položky filtruje vnější factory. Nečíselné textové id nevaliduje; chybějící tělo se nahradí prázdným a může v UI vypadat jako prázdný dokument.

**Volající a návaznosti:** DonationDocuments.fromJson pro každou Map položku.

**Čas a souběh:** Synchronní převod, nikoli stažení, překlad nebo ověření dokumentu.

<a id="symbol-8d2d1ba608a75df1"></a>

### `DonationDocuments`

**ID:** `SYMBOL-8d2d1ba608a75df1` · **Druh:** class · **Zdroj:** `mobile/lib/data/models/donation_models.dart:687–714`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DonationDocuments
```

**Účel:** Nese seznam dokumentů, jeho verzi a označení návrhu.

**Vstupy:** status:String?, version:String? a documents:List\<DonationDocument>.

**Výstup:** Datový objekt s getterem jeNavrh.

**Postup:** Uchovává pole; pouze přesné approved potlačí označení návrhu.

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Neprovádí právní posouzení. Final seznam nemusí být hluboce neměnný; verze může být null.

**Volající a návaznosti:** DonationApiClient.getDocuments a DarovaniDokumentyPage.

**Čas a souběh:** Snímek odpovědi pro jazyk, který tento objekt samostatně neuchovává.

<a id="symbol-3bf7b29526b7245e"></a>

### `DonationDocuments.new`

**ID:** `SYMBOL-3bf7b29526b7245e` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:689–693`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
const DonationDocuments({ this.status, this.version, this.documents = const [], })
```

**Účel:** Vytvoří obal seznamu dokumentů.

**Vstupy:** status a version default null, documents default const [].

**Výstup:** Nový DonationDocuments.

**Postup:** Přímo přiřadí hodnoty; předaný seznam nekopíruje.

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Nevynucuje texty, verzi ani známý stav; prázdný objekt zůstává návrhem.

**Volající a návaznosti:** DonationDocuments.fromJson a injektované dokumentové testy.

**Čas a souběh:** Synchronní vytvoření hodnoty, bez HTTP či schvalování.

<a id="symbol-00f3da069cee14f4"></a>

### `DonationDocuments.fromJson`

**ID:** `SYMBOL-00f3da069cee14f4` · **Druh:** constructor · **Zdroj:** `mobile/lib/data/models/donation_models.dart:695–705`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
factory DonationDocuments.fromJson(dynamic raw)
```

**Účel:** Přečte obálku dokumentů a převede jen její Map položky.

**Vstupy:** dynamic raw; status, version a documents.

**Výstup:** DonationDocuments s případným prázdným seznamem.

**Postup:** _map raw; status/version přes _str; _list documents projde, pouze Map převede přes DonationDocument.fromJson(_map(d)).

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Chybný obal nebo seznam může skončit prázdným výsledkem bez výjimky; jednotlivé chybné ne-map prvky vynechá. Neověřuje jazyk ani duplikátní id.

**Volající a návaznosti:** DonationApiClient.getDocuments.

**Čas a souběh:** Synchronní práce s jednou odpovědí; nekontroluje pořadí souběžných jazykových dotazů.

<a id="symbol-64737ca01e2ce986"></a>

### `DonationDocuments.jeNavrh`

**ID:** `SYMBOL-64737ca01e2ce986` · **Druh:** getter · **Zdroj:** `mobile/lib/data/models/donation_models.dart:713–713`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`), ne nad HEAD. Na HEAD se v souboru změnil jen `kDonationDefaultInterval` (+2 řádky); tělo této definice je se snímkem textově shodné, jen posunuté o 2 řádky. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
bool get jeNavrh
```

**Účel:** Určí konzervativní označení návrhu právních dokumentů.

**Vstupy:** Vlastní status:String?.

**Výstup:** bool.

**Postup:** Vrátí status != approved.

**Vedlejší účinky:** Pouze hodnoty v paměti; samotná definice nevolá HTTP, trezor, soubory, alarmy ani výpočet dávky.

**Chyby a meze:** Pouze přesně approved vrací false; null, draft i jiná velikost písmen zůstávají návrhem. False není nezávislé právní schválení.

**Volající a návaznosti:** V aplikaci ho od RUN10 (13. 11. 2026) nic nevolá: DarovaniDokumentyPage pruh NÁVRH už nezobrazuje a stav dokumentů jen načte. Getter čte jen test darovani_schranka_2026_10_25_test.dart (draft i prázdný objekt dávají true). Dokumentační komentář u pole status v modelu pruh dál zmiňuje.

**Čas a souběh:** Synchronní popisek nad posledním modelem, bez časové platnosti nebo verifikačního podpisu.

<a id="symbol-652cd34d924ff0e0"></a>

### `DonationApiClient.sendPackage`

**ID:** `SYMBOL-652cd34d924ff0e0` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:187–196`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DonationSendResult> sendPackage(int id)
```

**Účel:** Požádá server o odeslání konkrétního balíčku do přijímací schránky.

**Vstupy:** id:int; klient sám neověřuje kladnost, ready nebo vlastnictví.

**Výstup:** Future\<DonationSendResult>.

**Postup:** POST packagesPath/id/send; sendTimeout i receiveTimeout nastaví na 90 s; r.data předá tolerantní factory.

**Vedlejší účinky:** Deleguje jediný HTTP POST přes předaný Dio. Případné serverové účinky, zápis a doručení mají samostatný kontrakt.

**Chyby a meze:** Neověří status sent/already_sent, checksum ani výsledek výzkumného importu. Dio/parsing chyby propaguje; 90 s není zde vytvořený limit celé UI operace.

**Volající a návaznosti:** DarovaniCubit.odeslatBalicek; datová karta mu předřazuje potvrzovací dialog.

**Čas a souběh:** Samostatná Future bez lokální fronty, retry, CancelToken nebo zachycené generace účtu.

<a id="symbol-2bf8f0fe0781a90d"></a>

### `DonationApiClient.sendRevocation`

**ID:** `SYMBOL-2bf8f0fe0781a90d` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:198–206`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DonationRevocationSendResult> sendRevocation()
```

**Účel:** Požádá server o odeslání revokační zprávy přes vyhrazenou cestu.

**Vstupy:** Bez id nebo jiného explicitního parametru.

**Výstup:** Future\<DonationRevocationSendResult>.

**Postup:** POST revocationSendPath bez vlastního těla; zachová send/receive timeout na 90 s, odpověď r.data parsuje DonationRevocationSendResult.fromJson.

**Vedlejší účinky:** Deleguje jediný HTTP POST přes předaný Dio. Případné serverové účinky, zápis a doručení mají samostatný kontrakt.

**Chyby a meze:** Sám darování neodvolává ani nevybírá kliknuté package id. Bezvýjimečný návrat může mít revocation=null nebo neznámé počty. Dostupnost při vypnutém darování ověřuje samostatný serverový kontrakt.

**Volající a návaznosti:** DarovaniCubit.odeslatOdvolani používaný kartou, dialogem po revoke a předvýmazovou nabídkou.

**Čas a souběh:** Samostatný požadavek, bez transakce se revoke nebo následným mazáním účtu.

<a id="symbol-0481f84b9a0ad558"></a>

### `DonationApiClient.getDocuments`

**ID:** `SYMBOL-0481f84b9a0ad558` · **Druh:** method · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:208–216`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DonationDocuments> getDocuments(String lang)
```

**Účel:** Načte obálku dokumentů pro požadovaný jazyk.

**Vstupy:** lang:String, UI předává locale.languageCode.

**Výstup:** Future\<DonationDocuments>.

**Postup:** GET documentsPath s query lang; r.data předá DonationDocuments.fromJson.

**Vedlejší účinky:** Provádí HTTP GET; neukládá dokumenty do samostatného souboru nebo cache v tomto klientovi.

**Chyby a meze:** Jazyk lokálně nevaliduje a nekontroluje jazyk odpovědi. Chyby včetně 404/405 propaguje; unsupported text volí teprve caller. Komentář o serverovém fallbacku není realizován klientem.

**Volající a návaznosti:** DarovaniDokumentyPage přes otevritDokumentyDarovani, které injektuje tearoff api.getDocuments.

**Čas a souběh:** Přebírá globální Dio timeouty; žádná vlastní generation/cancel ochrana jazykových požadavků.

## Doplňkové kontrakty polí

<a id="field-82f9723d12de23ba"></a>

### `kDonationReasonCodes`

**Místní ID:** `FIELD-82f9723d12de23ba` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:13–46`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
const List<String> kDonationReasonCodes = <String>[
  'ok',
  'server_disabled',
  'no_recipients',
  'recipients_invalid',
  'encryption_unavailable',
  'consent_missing',
  'user_disabled',
  'revoked',
  'identity_secret_unreadable',
  'disk_low',
  'outbox_unwritable',
  'building',
  'timeout',
  'too_large',
  'rotace',
  // F9-S schránka (25. 10. 2026, backend ≥ 1.47.0): `POST /packages/{id}/send`
  // a `POST /revocation/send`.
  'dropbox_not_configured',
  'donation_disabled',
  'package_not_ready',
  'package_too_large',
  'dropbox_unreachable',
  'dropbox_rejected',
  // F9-S druhá vlna (25. 10. 2026).
  'not_revoked',
  'no_identity',
  'documents_unavailable',
  'cycle_data_not_collected',
  'cycle_consent_missing',
  'nevime',
];
```

**Účel:** Seznam 27 známých důvodů včetně pěti nových důvodů odvolání, dokumentů a cyklu.

**Vstupy:** List\<String>; dosavadních 22 rozšířeno o not_revoked, no_identity, documents_unavailable, cycle_data_not_collected a cycle_consent_missing.

**Výstup:** Hodnota pole kDonationReasonCodes.

**Postup:** Const seznam lokálně pojmenuje známé důvody; nevynucuje serverový enum ani neprovádí žádný požadavek.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Neobsahuje dvě místní chybové klasifikace a nevynucuje serverový enum.

**Volající a návaznosti:** Zdrojové testy darovani_stav_dk11_2026_10_23_test a [darovani_metadata_2026_10_25_test](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-65fd9e424143cfb6). textDuvodu má vlastní switch a tuto konstantu při běhu nečte.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-0dccac6a18691b6f"></a>

### `kDonationServerUnsupported`

**Místní ID:** `FIELD-0dccac6a18691b6f` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:59–61`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
const String kDonationServerUnsupported = 'server_unsupported';
```

**Účel:** Místní kompatibilitní důvod nepodporovaného rozhraní.

**Vstupy:** Přesný typ deklarace: String. Const server_unsupported.

**Výstup:** Hodnota pole kDonationServerUnsupported.

**Postup:** Vznik a změny: Const server_unsupported.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Nevypovídá nezávisle o verzi serveru.

**Volající a návaznosti:** DonationApiChyba.kodDuvodu: proStav+404 nebo noveRozhrani+404/405 bez rozpoznaných strojových kódů; poté UI vysvětlení.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-0f14c68d88da2f14"></a>

### `kDonationConnection`

**Místní ID:** `FIELD-0f14c68d88da2f14` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:63–64`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
const String kDonationConnection = 'spojeni';
```

**Účel:** Místní důvod chybějící HTTP odpovědi.

**Vstupy:** Přesný typ deklarace: String. Const spojeni.

**Výstup:** Hodnota pole kDonationConnection.

**Postup:** Vznik a změny: Const spojeni.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Nepopisuje přesnou síťovou příčinu.

**Volající a návaznosti:** DonationApiChyba.z a UI.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-e556f2ae38e1c442"></a>

### `kDonationConsentPurpose`

**Místní ID:** `FIELD-e556f2ae38e1c442` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:66–67`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
const String kDonationConsentPurpose = 'data_donation';
```

**Účel:** Společný klíč darovacího souhlasu.

**Vstupy:** Přesný typ deklarace: String. Const data_donation.

**Výstup:** Hodnota pole kDonationConsentPurpose.

**Postup:** Vznik a změny: Const data_donation.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není totéž jako model_training.

**Volající a návaznosti:** Průvodce texty/verze/grant.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-221f8206912f7318"></a>

### `kDonationIntervals`

**Místní ID:** `FIELD-221f8206912f7318` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:69–70`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
const List<int> kDonationIntervals = <int>[1, 7, 30];
```

**Účel:** Povolené mobilní volby četnosti ve dnech.

**Vstupy:** Přesný typ deklarace: List\<int>. Const [1,7,30].

**Výstup:** Hodnota pole kDonationIntervals.

**Postup:** Vznik a změny: Const [1,7,30].

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Neurčuje přesný čas dokončení balíčku.

**Volající a návaznosti:** Výběr intervalu a vychoziInterval.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-8d628a5a1399b838"></a>

### `kDonationDefaultInterval`

**Místní ID:** `FIELD-8d628a5a1399b838` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:72–75`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
const int kDonationDefaultInterval = 1;
```

**Účel:** Náhradní četnost při neplatné nebo chybějící uložené hodnotě.

**Vstupy:** Přesný typ deklarace: int. Konstanta 1 den.

**Výstup:** Hodnota pole kDonationDefaultInterval.

**Postup:** Konstanta 1 den. Do 5. 11. 2026 platilo 7 dní; změna RUN8 B8-M sjednotila mobil s výchozí hodnotou serveru (podle komentáře ve zdroji migrace 0109, `server_default 1`). Povolené volby 1, 7 a 30 dní se nemění. Změna je i ve vydaném APK 1.44.0+58.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Nenahrazuje serverový nextDueAt. Platný uložený interval 1, 7 nebo 30 nepřepisuje; uplatní se jen při chybějící nebo nepodporované uložené hodnotě.

**Volající a návaznosti:** DonationStatus.vychoziInterval a inicializační hodnota _interval průvodce před GET. Po úspěšném GET průvodce používá vlastní fallback kDonationWizardInterval; obě konstanty mají nyní hodnotu 1.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-c65fe63d98e7b83d"></a>

### `kDonationCoreCategories`

**Místní ID:** `FIELD-c65fe63d98e7b83d` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:77–87`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
const Set<String> kDonationCoreCategories = <String>{
  'glucose',
  'insulin',
  'carbs',
  'rescue',
  'profile',
  'sensors',
};
```

**Účel:** Šest uzamčených kategorií jádra.

**Vstupy:** Přesný typ deklarace: Set\<String>. Const glucose,insulin,carbs,rescue,profile,sensors.

**Výstup:** Hodnota pole kDonationCoreCategories.

**Postup:** Vznik a změny: Const glucose,insulin,carbs,rescue,profile,sensors.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Chybějící položky katalogu se tím automaticky nepřidají do mapy.

**Volající a návaznosti:** DonationCategory.povinna a výběr/UI.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-dcd1e288638fdace"></a>

### `kDonationOptionalCategories`

**Místní ID:** `FIELD-dcd1e288638fdace` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:89–103`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
const Set<String> kDonationOptionalCategories = <String>{
  'macros',
  'bolus_suggestions',
  'iob',
  'alerts',
  'garmin',
  'oura',
  'health_connect',
  'body',
  // F9-S druhá vlna: těhotenství (z profilu) a menstruační cyklus
  // (appka ho dnes z Health Connect nečte ⇒ `cycle_data_not_collected`).
  'cycle',
};
```

Značky z komentářů kódu jsou v citacích vynechané.

**Účel:** Devět známých volitelných kategorií včetně cycle.

**Vstupy:** Set\<String>: macros, bolus_suggestions, iob, alerts, garmin, oura, health_connect, body a cycle.

**Výstup:** Hodnota pole kDonationOptionalCategories.

**Postup:** Const množina ovlivní defaultOn u nepředané uložené volby; přítomnost klíče nedokládá aktuální serverový katalog nebo sběr dat.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Uložená true má v modelovém výběru přednost. Průvodce navíc resetuje cycle a vyžaduje vlastní souhlas; tato množina jej sama nezaznamenává.

**Volající a návaznosti:** DonationCategory.volitelna a vychoziVyber.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-2dda2c32919107bf"></a>

### `DonationCategory.key`

**Místní ID:** `FIELD-2dda2c32919107bf` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:197–197`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String key;
```

**Účel:** Identifikátor kategorie.

**Vstupy:** Přesný typ deklarace: String. JSON key přes _str, fallback prázdno; konstruktor required.

**Výstup:** Hodnota pole DonationCategory.key.

**Postup:** Vznik a změny: JSON key přes _str, fallback prázdno; konstruktor required.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Numerický nebo whitespace klíč může parser přijmout.

**Volající a návaznosti:** Povinnost,volitelnost,název a mapa výběru.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-1ebafb49e0c020c4"></a>

### `DonationCategory.defaultOn`

**Místní ID:** `FIELD-1ebafb49e0c020c4` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:199–201`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final bool defaultOn;
```

**Účel:** Výchozí hodnota deklarovaná katalogem.

**Vstupy:** Přesný typ deklarace: bool. JSON default přes _bool, fallback false; konstruktor required.

**Výstup:** Hodnota pole DonationCategory.defaultOn.

**Postup:** Vznik a změny: JSON default přes _bool, fallback false; konstruktor required.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Známou volitelnou kategorii sám nezapne.

**Volající a návaznosti:** vychoziVyber u neuložené neznámé kategorie.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-68b8f9d6870f27c2"></a>

### `DonationCategory.risk`

**Místní ID:** `FIELD-68b8f9d6870f27c2` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:202–202`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final DonationRisk risk;
```

**Účel:** Kategorie rizika pro soukromí.

**Vstupy:** Přesný typ deklarace: DonationRisk. JSON risk přes parseDonationRisk; konstruktor required.

**Výstup:** Hodnota pole DonationCategory.risk.

**Postup:** Vznik a změny: JSON risk přes parseDonationRisk; konstruktor required.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Neznámá hodnota není nízké riziko; není klinické skóre.

**Volající a návaznosti:** Ikona,barva a textRizika.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-cc738e48439022ee"></a>

### `DonationCategory.hasData`

**Místní ID:** `FIELD-cc738e48439022ee` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:204–205`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final bool? hasData;
```

**Účel:** Přítomnost dat podle serveru.

**Vstupy:** Přesný typ deklarace: bool?. JSON has_data přes _bool, default null.

**Výstup:** Hodnota pole DonationCategory.hasData.

**Postup:** Vznik a změny: JSON has_data přes _bool, default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Null není false a neblokuje výběr.

**Volající a návaznosti:** Šedý popis Zatím žádná data při false.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-d006d981c9a51a9a"></a>

### `DonationRecipient.label`

**Místní ID:** `FIELD-d006d981c9a51a9a` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:223–223`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String label;
```

**Účel:** Zobrazovaný název příjemce.

**Vstupy:** Přesný typ deklarace: String. JSON label přes _str, fallback ?.

**Výstup:** Hodnota pole DonationRecipient.label.

**Postup:** Vznik a změny: JSON label přes _str, fallback ?.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není nezávislé ověření identity příjemce.

**Volající a návaznosti:** Účel průvodce.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-ed2011d0b73d71e0"></a>

### `DonationRecipient.fingerprint`

**Místní ID:** `FIELD-ed2011d0b73d71e0` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:224–224`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String fingerprint;
```

**Účel:** Krátký otisk klíče příjemce.

**Vstupy:** Přesný typ deklarace: String. JSON fingerprint_short přes _str,fallback ?.

**Výstup:** Hodnota pole DonationRecipient.fingerprint.

**Postup:** Vznik a změny: JSON fingerprint_short přes _str,fallback ?.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není soukromý klíč ani automatické potvrzení důvěry.

**Volající a návaznosti:** SelectableText účelu a porovnání uživatelem.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-22263ce0b929de5e"></a>

### `DonationSettings.enabled`

**Místní ID:** `FIELD-22263ce0b929de5e` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:253–253`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final bool? enabled;
```

**Účel:** Uložené zapnutí v nastavení.

**Vstupy:** Přesný typ deklarace: bool?. JSON enabled přes _bool, default null.

**Výstup:** Hodnota pole DonationSettings.enabled.

**Postup:** Vznik a změny: JSON enabled přes _bool, default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Neznámé není v tomto DTO false.

**Volající a návaznosti:** Stavová datová smlouva; hlavní UI používá top-level enabled.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-2c2631829391bc35"></a>

### `DonationSettings.categories`

**Místní ID:** `FIELD-2c2631829391bc35` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:254–254`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final Map<String, bool> categories;
```

**Účel:** Uložené volby kategorií.

**Vstupy:** Přesný typ deklarace: Map<String, bool>. JSON categories přes _bools, default {}.

**Výstup:** Hodnota pole DonationSettings.categories.

**Postup:** Vznik a změny: JSON categories přes _bools, default {}.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Ne-bool hodnoty se vynechají; mapa není hluboce neměnná.

**Volající a návaznosti:** vychoziVyber a formuláře.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-bdeac939fef3ad8b"></a>

### `DonationSettings.intervalDays`

**Místní ID:** `FIELD-bdeac939fef3ad8b` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:255–255`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final int? intervalDays;
```

**Účel:** Uložená četnost ve dnech.

**Vstupy:** Přesný typ deklarace: int?. JSON interval_days přes _int,default null.

**Výstup:** Hodnota pole DonationSettings.intervalDays.

**Postup:** Vznik a změny: JSON interval_days přes _int,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Parser nevaliduje 1/7/30; getter ano.

**Volající a návaznosti:** DonationStatus.vychoziInterval v editoru a přímá kontrola uložené hodnoty v _DarovaniPruvodcePageState._nactiStav.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-f7f0cac83cff013c"></a>

### `DonationSettings.nextDueAt`

**Místní ID:** `FIELD-f7f0cac83cff013c` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:256–256`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final DateTime? nextDueAt;
```

**Účel:** Termín další tvorby v nastavení.

**Vstupy:** Přesný typ deklarace: DateTime?. JSON next_due_at přes _date,default null.

**Výstup:** Hodnota pole DonationSettings.nextDueAt.

**Postup:** Vznik a změny: JSON next_due_at přes _date,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Nejde o garanci skutečného dokončení.

**Volající a návaznosti:** Fallback hlavní karty.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-10fdd7515e11f0f4"></a>

### `DonationSettings.lastPackageAt`

**Místní ID:** `FIELD-10fdd7515e11f0f4` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:257–257`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final DateTime? lastPackageAt;
```

**Účel:** Datum poslední tvorby v nastavení.

**Vstupy:** Přesný typ deklarace: DateTime?. JSON last_package_at přes _date,default null.

**Výstup:** Hodnota pole DonationSettings.lastPackageAt.

**Postup:** Vznik a změny: JSON last_package_at přes _date,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není potvrzení přijetí příjemcem.

**Volající a návaznosti:** Fallback hlavní karty.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-68fb91945d450421"></a>

### `DonationSettings.lastReasonCode`

**Místní ID:** `FIELD-68fb91945d450421` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:258–258`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? lastReasonCode;
```

**Účel:** Poslední důvod uložený s nastavením.

**Vstupy:** Přesný typ deklarace: String?. JSON last_reason_code přes _str,default null.

**Výstup:** Hodnota pole DonationSettings.lastReasonCode.

**Postup:** Vznik a změny: JSON last_reason_code přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Hlavní důvod UI čte z top-level reasonCode, ne automaticky odsud.

**Volající a návaznosti:** Datový model nastavení.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-b582ae4a48434cf3"></a>

### `DonationPackage.id`

**Místní ID:** `FIELD-b582ae4a48434cf3` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:331–332`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final int? id;
```

**Účel:** Číselné serverové ID konkrétního balíčku.

**Vstupy:** Přesný typ deklarace: int?. JSON id přes _int; required nullable v konstruktoru.

**Výstup:** Hodnota pole DonationPackage.id.

**Postup:** Vznik a změny: JSON id přes _int; required nullable v konstruktoru.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Null odmítá Cubit, UI samotné tlačítka podle ID neblokuje.

**Volající a návaznosti:** Preview/download/delete/send cesty a klíč karty. Cubit kontroluje null před všemi těmito ID akcemi; přímý klient stejnou bránu nemá.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-81db3ef2f162103a"></a>

### `DonationPackage.donationId`

**Místní ID:** `FIELD-81db3ef2f162103a` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:333–333`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? donationId;
```

**Účel:** Identifikátor balíčku pro náhradní jméno souboru.

**Vstupy:** Přesný typ deklarace: String?. JSON donation_id přes _str,default null.

**Výstup:** Hodnota pole DonationPackage.donationId.

**Postup:** Vznik a změny: JSON donation_id přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není donorId identity dárce.

**Volající a návaznosti:** downloadPackage fallback názvu.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-327256b5bad6c1c2"></a>

### `DonationPackage.kind`

**Místní ID:** `FIELD-327256b5bad6c1c2` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:335–336`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final String? kind;
```

**Účel:** Druh data nebo revocation.

**Vstupy:** Přesný typ deklarace: String?. JSON kind přes _str,default null.

**Výstup:** Hodnota pole DonationPackage.kind.

**Postup:** Vznik a změny: JSON kind přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Neznámý druh se nepokládá za revocation.

**Volající a návaznosti:** jeOdvolani, typ karty a přípona.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-c8b01513c72639fe"></a>

### `DonationPackage.status`

**Místní ID:** `FIELD-c8b01513c72639fe` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:338–339`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final String? status;
```

**Účel:** Serverový životní stav balíčku.

**Vstupy:** Přesný typ deklarace: String?. JSON status přes _str,default null.

**Výstup:** Hodnota pole DonationPackage.status.

**Postup:** Vznik a změny: JSON status přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Textový stav není uzavřený enum. jePripraven vyžaduje ready, jeKeStazeni připouští ready/sent a jeOdeslan také sent; to samo nekontroluje soubor nebo doručení.

**Volající a návaznosti:** jePripraven, jeKeStazeni, jeOdeslan a karta dostupných akcí.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-c6620884f2ef4b1d"></a>

### `DonationPackage.reasonCode`

**Místní ID:** `FIELD-c6620884f2ef4b1d` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:340–340`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? reasonCode;
```

**Účel:** Důvod neúspěchu nebo změny balíčku.

**Vstupy:** Přesný typ deklarace: String?. JSON reason_code přes _str,default null.

**Výstup:** Hodnota pole DonationPackage.reasonCode.

**Postup:** Vznik a změny: JSON reason_code přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Nejde o top-level stav dostupnosti.

**Volající a návaznosti:** Karta při failed/deleted nebo non-ok.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-b8327f26869b3de5"></a>

### `DonationPackage.createdAt`

**Místní ID:** `FIELD-b8327f26869b3de5` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:341–341`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final DateTime? createdAt;
```

**Účel:** Okamžik vytvoření záznamu.

**Vstupy:** Přesný typ deklarace: DateTime?. JSON created_at přes _date,default null.

**Výstup:** Hodnota pole DonationPackage.createdAt.

**Postup:** Vznik a změny: JSON created_at přes _date,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Neznamená dokončení ready souboru.

**Volající a návaznosti:** Karta a poslední balíček.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-55c31efc4586b347"></a>

### `DonationPackage.readyAt`

**Místní ID:** `FIELD-55c31efc4586b347` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:342–342`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final DateTime? readyAt;
```

**Účel:** Okamžik serverového připravení.

**Vstupy:** Přesný typ deklarace: DateTime?. JSON ready_at přes _date,default null.

**Výstup:** Hodnota pole DonationPackage.readyAt.

**Postup:** Vznik a změny: JSON ready_at přes _date,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není downloadedAt ani potvrzení sdílení.

**Volající a návaznosti:** Datová smlouva; karta jej přímo nevypisuje.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-1ad05df5f5d1a345"></a>

### `DonationPackage.periodFrom`

**Místní ID:** `FIELD-1ad05df5f5d1a345` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:344–345`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final String? periodFrom;
```

**Účel:** Začátek posunutého období.

**Vstupy:** Přesný typ deklarace: String?. JSON period_shifted.from přes _str,default null.

**Výstup:** Hodnota pole DonationPackage.periodFrom.

**Postup:** Vznik a změny: JSON period_shifted.from přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Je řetězec ze serveru, nikoli skutečné datum původních zdravotních dat.

**Volající a návaznosti:** Text období karty.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-d76d5ff087563f78"></a>

### `DonationPackage.periodTo`

**Místní ID:** `FIELD-d76d5ff087563f78` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:346–346`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? periodTo;
```

**Účel:** Konec posunutého období.

**Vstupy:** Přesný typ deklarace: String?. JSON period_shifted.to přes _str,default null.

**Výstup:** Hodnota pole DonationPackage.periodTo.

**Postup:** Vznik a změny: JSON period_shifted.to přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Neověřuje se místní chronologické pořadí.

**Volající a návaznosti:** Text období karty.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-ba082935b83d8bdd"></a>

### `DonationPackage.counts`

**Místní ID:** `FIELD-ba082935b83d8bdd` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:347–347`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final Map<String, int> counts;
```

**Účel:** Počty souborových záznamů balíčku.

**Vstupy:** Přesný typ deklarace: Map<String, int>. JSON counts přes _counts,default {}.

**Výstup:** Hodnota pole DonationPackage.counts.

**Postup:** Vznik a změny: JSON counts přes _counts,default {}.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Nevaliduje nezápornost nebo úplnost; UI karty počty přímo nevypisuje.

**Volající a návaznosti:** Datová smlouva balíčku.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-a299de0121380c9a"></a>

### `DonationPackage.sizeBytes`

**Místní ID:** `FIELD-a299de0121380c9a` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:348–348`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final int? sizeBytes;
```

**Účel:** Velikost serverového souboru v bajtech.

**Vstupy:** Přesný typ deklarace: int?. JSON size_bytes přes _int,default null.

**Výstup:** Hodnota pole DonationPackage.sizeBytes.

**Postup:** Vznik a změny: JSON size_bytes přes _int,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Null není nula; v mobilu nejde o download limit.

**Volající a návaznosti:** formatVelikost na kartě.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-7c29de382578cd1a"></a>

### `DonationPackage.sha256Short`

**Místní ID:** `FIELD-7c29de382578cd1a` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:349–349`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? sha256Short;
```

**Účel:** Krátký kontrolní otisk souboru.

**Vstupy:** Přesný typ deklarace: String?. JSON sha256_short přes _str,default null.

**Výstup:** Hodnota pole DonationPackage.sha256Short.

**Postup:** Vznik a změny: JSON sha256_short přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Mobil jej nepoužívá k ověření stažených bajtů.

**Volající a návaznosti:** Datová smlouva balíčku.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-2d679cde1e0e670d"></a>

### `DonationPackage.downloadedAt`

**Místní ID:** `FIELD-2d679cde1e0e670d` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:350–350`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final DateTime? downloadedAt;
```

**Účel:** Serverový záznam obsluhy stažení.

**Vstupy:** Přesný typ deklarace: DateTime?. JSON downloaded_at přes _date,default null.

**Výstup:** Hodnota pole DonationPackage.downloadedAt.

**Postup:** Vznik a změny: JSON downloaded_at přes _date,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Server jej zapisuje před vrácením Response; není důkaz doručení telefonu/příjemci.

**Volající a návaznosti:** Datum Staženo na kartě.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-a8107b1b4d716c97"></a>

### `DonationStatus.available`

**Místní ID:** `FIELD-a8107b1b4d716c97` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:432–432`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final bool available;
```

**Účel:** Dostupnost zapínání/tvorby podle odpovědi.

**Vstupy:** Přesný typ deklarace: bool. JSON available přes _bool,fail-closed false; konstruktor required.

**Výstup:** Hodnota pole DonationStatus.available.

**Postup:** Vznik a změny: JSON available přes _bool,fail-closed false; konstruktor required.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není přímé čtení aktuálního ENV souboru.

**Volající a návaznosti:** Nadpis, tlačítka a průvodce.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-5db161670ead73be"></a>

### `DonationStatus.reasonCode`

**Místní ID:** `FIELD-5db161670ead73be` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:434–435`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final String? reasonCode;
```

**Účel:** Vysvětlení top-level stavu.

**Vstupy:** Přesný typ deklarace: String?. JSON reason_code přes _str,default null.

**Výstup:** Hodnota pole DonationStatus.reasonCode.

**Postup:** Vznik a změny: JSON reason_code přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Null má neznámé vysvětlení; u available true nemusí být řádek zobrazen.

**Volající a návaznosti:** textDuvodu a podmínka Proč.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-2b87c7170629d73c"></a>

### `DonationStatus.enabled`

**Místní ID:** `FIELD-2b87c7170629d73c` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:436–436`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final bool enabled;
```

**Účel:** Současné zapnutí darování uživatele.

**Vstupy:** Přesný typ deklarace: bool. JSON enabled přes _bool,default false.

**Výstup:** Hodnota pole DonationStatus.enabled.

**Postup:** Vznik a změny: JSON enabled přes _bool,default false.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Dostupnost a zapnutí jsou různé osy.

**Volající a návaznosti:** Pauza versus Zapnout, tvorba a odvolání.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-3cf80aa5208c10e8"></a>

### `DonationStatus.consentGranted`

**Místní ID:** `FIELD-3cf80aa5208c10e8` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:437–437`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final bool? consentGranted;
```

**Účel:** Udělení data_donation podle snapshotu.

**Vstupy:** Přesný typ deklarace: bool?. JSON consent.granted přes _bool,default null.

**Výstup:** Hodnota pole DonationStatus.consentGranted.

**Postup:** Vznik a změny: JSON consent.granted přes _bool,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Null se pro odvolací tlačítko chová jako false, ne jako prokázané odvolání.

**Volající a návaznosti:** Podmínka dostupnosti odvolání.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-20dbb333f0fae1d5"></a>

### `DonationStatus.consentVersion`

**Místní ID:** `FIELD-20dbb333f0fae1d5` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:438–438`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? consentVersion;
```

**Účel:** Verze souhlasu ve statusu.

**Vstupy:** Přesný typ deklarace: String?. JSON consent.version přes _str,default null.

**Výstup:** Hodnota pole DonationStatus.consentVersion.

**Postup:** Vznik a změny: JSON consent.version přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Průvodce uděluje verzi z načtených textů, nikoli automaticky odsud.

**Volající a návaznosti:** Datová smlouva statusu.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-fe89abbafcf59495"></a>

### `DonationStatus.identityExists`

**Místní ID:** `FIELD-fe89abbafcf59495` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:439–439`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final bool? identityExists;
```

**Účel:** Existence darovací identity.

**Vstupy:** Přesný typ deklarace: bool?. JSON identity.exists přes _bool,default null.

**Výstup:** Hodnota pole DonationStatus.identityExists.

**Postup:** Vznik a změny: JSON identity.exists přes _bool,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není stejná jako enabled.

**Volající a návaznosti:** Podmínka odvolacího tlačítka.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-43982324a6dbd9eb"></a>

### `DonationStatus.donorIdShort`

**Místní ID:** `FIELD-43982324a6dbd9eb` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:440–440`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? donorIdShort;
```

**Účel:** Zkrácený identifikátor dárce.

**Vstupy:** Přesný typ deklarace: String?. JSON identity.donor_id_short přes _str,default null.

**Výstup:** Hodnota pole DonationStatus.donorIdShort.

**Postup:** Vznik a změny: JSON identity.donor_id_short přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není plný donorId pro ruční revokaci.

**Volající a návaznosti:** Datová smlouva statusu.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-e45ce55a1dd46621"></a>

### `DonationStatus.revocationCodeShown`

**Místní ID:** `FIELD-e45ce55a1dd46621` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:441–441`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final bool? revocationCodeShown;
```

**Účel:** Serverová evidence dřívějšího vydání kódu.

**Vstupy:** Přesný typ deklarace: bool?. JSON identity.revocation_code_shown přes _bool,default null.

**Výstup:** Hodnota pole DonationStatus.revocationCodeShown.

**Postup:** Vznik a změny: JSON identity.revocation_code_shown přes _bool,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Nedokazuje, že uživatel odpověď obdržel nebo si kód uchoval.

**Volající a návaznosti:** Datová smlouva statusu.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-72a011d49ab077c9"></a>

### `DonationStatus.settings`

**Místní ID:** `FIELD-72a011d49ab077c9` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:442–442`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final DonationSettings settings;
```

**Účel:** Uložené uživatelské nastavení.

**Vstupy:** Přesný typ deklarace: DonationSettings. Factory načte settings přes _map a DonationSettings.fromJson, potom přes sVolbami doplní null kontaktní/domácnostní hodnoty z kořene odpovědi. Přímý konstruktor má výchozí const DonationSettings().

**Výstup:** Hodnota pole DonationStatus.settings.

**Postup:** Factory načte settings přes _map a DonationSettings.fromJson, potom přes sVolbami doplní null kontaktní/domácnostní hodnoty z kořene odpovědi. Přímý konstruktor má výchozí const DonationSettings().

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Prázdný DTO nevytváří serverový stav.

**Volající a návaznosti:** Počáteční výběr/interval a fallback datumů.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-23355403421ea729"></a>

### `DonationStatus.lastPackage`

**Místní ID:** `FIELD-23355403421ea729` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:443–443`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final DonationPackage? lastPackage;
```

**Účel:** Poslední serverový záznam balíčku.

**Vstupy:** Přesný typ deklarace: DonationPackage?. JSON last_package pouze Map, jinak null.

**Výstup:** Hodnota pole DonationStatus.lastPackage.

**Postup:** Vznik a změny: JSON last_package pouze Map, jinak null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Nenulový model může mít null ID nebo createdAt.

**Volající a návaznosti:** Poslední datum hlavní karty.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-e2004293dd2a21ac"></a>

### `DonationStatus.nextDueAt`

**Místní ID:** `FIELD-e2004293dd2a21ac` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:444–444`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final DateTime? nextDueAt;
```

**Účel:** Vrcholový plánovaný termín dalšího balíčku.

**Vstupy:** Přesný typ deklarace: DateTime?. JSON next_due_at přes _date,default null.

**Výstup:** Hodnota pole DonationStatus.nextDueAt.

**Postup:** Vznik a změny: JSON next_due_at přes _date,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není garance ani stav časovače v mobilu.

**Volající a návaznosti:** Hlavní karta s fallback settings.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-7cbc3de445b94169"></a>

### `DonationStatus.recipients`

**Místní ID:** `FIELD-7cbc3de445b94169` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:445–445`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final List<DonationRecipient> recipients;
```

**Účel:** Příjemci a otisky pro šifrování.

**Vstupy:** Přesný typ deklarace: List\<DonationRecipient>. JSON recipients List; jen Map položky,default [].

**Výstup:** Hodnota pole DonationStatus.recipients.

**Postup:** Vznik a změny: JSON recipients List; jen Map položky,default [].

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není seznam adres automatického odeslání.

**Volající a návaznosti:** Účel průvodce.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-44c71bf5baae0719"></a>

### `DonationStatus.recipientsOverriddenByEnv`

**Místní ID:** `FIELD-44c71bf5baae0719` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:446–446`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final bool recipientsOverriddenByEnv;
```

**Účel:** Varování o přepsání příjemců konfigurací prostředí.

**Vstupy:** Přesný typ deklarace: bool. JSON recipients_overridden_by_env přes _bool,default false.

**Výstup:** Hodnota pole DonationStatus.recipientsOverriddenByEnv.

**Postup:** Vznik a změny: JSON recipients_overridden_by_env přes _bool,default false.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** False po chybějícím poli není nezávislý audit skutečné konfigurace.

**Volající a návaznosti:** Červené varování hlavní karty a účelu.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-224f6a1d21877c34"></a>

### `DonationStatus.formatVersion`

**Místní ID:** `FIELD-224f6a1d21877c34` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:447–447`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? formatVersion;
```

**Účel:** Verze formátu balíčku podle serveru.

**Vstupy:** Přesný typ deklarace: String?. JSON format_version přes _str,default null.

**Výstup:** Hodnota pole DonationStatus.formatVersion.

**Postup:** Vznik a změny: JSON format_version přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Mobil podle ní neprovádí vlastní kryptografickou kompatibilitu.

**Volající a návaznosti:** Datová smlouva statusu.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-b000733385a3f30c"></a>

### `DonationStatus.catalog`

**Místní ID:** `FIELD-b000733385a3f30c` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:448–448`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final List<DonationCategory> catalog;
```

**Účel:** Katalog nabízených kategorií.

**Vstupy:** Přesný typ deklarace: List\<DonationCategory>. JSON categories_catalog List; jen Map s _str(key)!=null,default [].

**Výstup:** Hodnota pole DonationStatus.catalog.

**Postup:** Vznik a změny: JSON categories_catalog List; jen Map s _str(key)!=null,default [].

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Filtr nekontroluje unikátnost klíčů ani přítomnost celého jádra.

**Volající a návaznosti:** vychoziVyber a KategoriePrepinace.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-d4fdea1651ac096b"></a>

### `DonationPreview.counts`

**Místní ID:** `FIELD-d4fdea1651ac096b` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:525–525`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final Map<String, int> counts;
```

**Účel:** Předběžné počty záznamů jednotlivých výstupů.

**Vstupy:** Přesný typ deklarace: Map<String, int>. JSON counts přes _counts,default {}.

**Výstup:** Hodnota pole DonationPreview.counts.

**Postup:** Vznik a změny: JSON counts přes _counts,default {}.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Prázdno není automaticky chybou a stále umožní nenulový model.

**Volající a návaznosti:** Řádky náhledu.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-85453e1b228c4a89"></a>

### `DonationPreview.periodFrom`

**Místní ID:** `FIELD-85453e1b228c4a89` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:526–526`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? periodFrom;
```

**Účel:** Začátek posunutého náhledového období.

**Vstupy:** Přesný typ deklarace: String?. JSON period.from přes _str,default null.

**Výstup:** Hodnota pole DonationPreview.periodFrom.

**Postup:** Vznik a změny: JSON period.from přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není původní skutečné datum.

**Volající a návaznosti:** Náhledový text období.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-a1e780ac4a96ad5e"></a>

### `DonationPreview.periodTo`

**Místní ID:** `FIELD-a1e780ac4a96ad5e` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:527–527`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? periodTo;
```

**Účel:** Konec posunutého náhledového období.

**Vstupy:** Přesný typ deklarace: String?. JSON period.to přes _str,default null.

**Výstup:** Hodnota pole DonationPreview.periodTo.

**Postup:** Vznik a změny: JSON period.to přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Nemá místní kontrolu pořadí.

**Volající a návaznosti:** Náhledový text období.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-2311cd56587c970f"></a>

### `DonationPreview.removed`

**Místní ID:** `FIELD-2311cd56587c970f` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:528–528`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final List<String> removed;
```

**Účel:** Vysvětlující položky odstraněné z náhledu.

**Vstupy:** Přesný typ deklarace: List\<String>. JSON removed List; _str nenull položky,default [].

**Výstup:** Hodnota pole DonationPreview.removed.

**Postup:** Vznik a změny: JSON removed List; _str nenull položky,default [].

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Stará testová fixture meal_name nepopisuje současný skutečný export.

**Volající a návaznosti:** Seznam odrážek v náhledu.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-68eac194b3cdcccb"></a>

### `DonationPreview.previewText`

**Místní ID:** `FIELD-68eac194b3cdcccb` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:529–529`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? previewText;
```

**Účel:** Čitelná ukázka obsahu.

**Vstupy:** Přesný typ deklarace: String?. JSON preview_text jen String,default null; prázdný String povolen.

**Výstup:** Hodnota pole DonationPreview.previewText.

**Postup:** Vznik a změny: JSON preview_text jen String,default null; prázdný String povolen.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Chybějící text sám neblokuje Dále, pokud model existuje.

**Volající a návaznosti:** Rozbalovací SelectableText.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-245ecf9be6c96c2f"></a>

### `DonationPreview.sampleWindowDays`

**Místní ID:** `FIELD-245ecf9be6c96c2f` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:530–530`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final int? sampleWindowDays;
```

**Účel:** Rozsah vzorku ukázky ve dnech.

**Vstupy:** Přesný typ deklarace: int?. JSON sample_window_days přes _int,default null.

**Výstup:** Hodnota pole DonationPreview.sampleWindowDays.

**Postup:** Vznik a změny: JSON sample_window_days přes _int,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** UI hodnotu přímo nezobrazuje a nevaliduje kladnost.

**Volající a návaznosti:** Datová smlouva preview.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-70d4888c05b20e82"></a>

### `DonationEnableResult.enabled`

**Místní ID:** `FIELD-70d4888c05b20e82` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:555–555`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final bool? enabled;
```

**Účel:** Vrácené zapnutí po enable.

**Vstupy:** Přesný typ deklarace: bool?. JSON enabled přes _bool,default null.

**Výstup:** Hodnota pole DonationEnableResult.enabled.

**Postup:** Vznik a změny: JSON enabled přes _bool,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Průvodce před přechodem na kód nevyžaduje enabled==true.

**Volající a návaznosti:** Datový výsledek průvodce.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-3dae227ae295d564"></a>

### `DonationEnableResult.donorId`

**Místní ID:** `FIELD-3dae227ae295d564` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:556–556`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? donorId;
```

**Účel:** Plný identifikátor darovací identity.

**Vstupy:** Přesný typ deklarace: String?. JSON donor_id přes _str,default null.

**Výstup:** Hodnota pole DonationEnableResult.donorId.

**Postup:** Vznik a změny: JSON donor_id přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není donationId konkrétního souboru.

**Volající a návaznosti:** Výsledek enable.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-3484d13b9df784f8"></a>

### `DonationEnableResult.revocationCode`

**Místní ID:** `FIELD-3484d13b9df784f8` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:558–559`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final String? revocationCode;
```

**Účel:** Jednorázově vrácený odvolací kód.

**Vstupy:** Přesný typ deklarace: String?. JSON revocation_code přes _str,default null.

**Výstup:** Hodnota pole DonationEnableResult.revocationCode.

**Postup:** Vznik a změny: JSON revocation_code přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Ztracená odpověď nemusí umožnit opakované vydání.

**Volající a návaznosti:** Automatické uložení a kódový krok.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-c99d1d23435072c7"></a>

### `DonationEnableResult.revocationCodeAlreadyShown`

**Místní ID:** `FIELD-c99d1d23435072c7` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:560–560`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final bool revocationCodeAlreadyShown;
```

**Účel:** Příznak dřívějšího vydání kódu.

**Vstupy:** Přesný typ deklarace: bool. JSON revocation_code_already_shown přes _bool,default false.

**Výstup:** Hodnota pole DonationEnableResult.revocationCodeAlreadyShown.

**Postup:** Vznik a změny: JSON revocation_code_already_shown přes _bool,default false.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není důkaz skutečného zobrazení na telefonu.

**Volající a návaznosti:** Věta při chybějícím kódu.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-d1880189c7863dcf"></a>

### `DonationEnableResult.nextDueAt`

**Místní ID:** `FIELD-d1880189c7863dcf` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:561–561`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final DateTime? nextDueAt;
```

**Účel:** Plán další tvorby po zapnutí.

**Vstupy:** Přesný typ deklarace: DateTime?. JSON next_due_at přes _date,default null.

**Výstup:** Hodnota pole DonationEnableResult.nextDueAt.

**Postup:** Vznik a změny: JSON next_due_at přes _date,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Null se zobrazuje jako neznámý termín.

**Volající a návaznosti:** Hotovo v průvodci.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-5de5d637874d8b5f"></a>

### `DonationRevokeResult.revoked`

**Místní ID:** `FIELD-5de5d637874d8b5f` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:588–588`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final bool? revoked;
```

**Účel:** Serverový příznak odvolání.

**Vstupy:** Přesný typ deklarace: bool?. JSON revoked přes _bool,default null.

**Výstup:** Hodnota pole DonationRevokeResult.revoked.

**Postup:** Vznik a změny: JSON revoked přes _bool,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Mobilní úspěšná větev ho samostatně nekontroluje; normální aktuální služba vrací true.

**Volající a návaznosti:** Datový výsledek revoke.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-5de42b9e18ec03e6"></a>

### `DonationRevokeResult.deletedPackages`

**Místní ID:** `FIELD-5de42b9e18ec03e6` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:590–591`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final int? deletedPackages;
```

**Účel:** Počet odstraněných serverových datových balíčků.

**Vstupy:** Přesný typ deklarace: int?. JSON deleted_packages přes _int,default null.

**Výstup:** Hodnota pole DonationRevokeResult.deletedPackages.

**Postup:** Vznik a změny: JSON deleted_packages přes _int,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Null nesmí být vymyšlená nula a nepočítá již sdílené kopie příjemců.

**Volající a návaznosti:** Výsledkový dialog.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-e25cb54fe301aa86"></a>

### `DonationRevokeResult.revocationPackage`

**Místní ID:** `FIELD-e25cb54fe301aa86` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:592–592`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final DonationPackage? revocationPackage;
```

**Účel:** Připravená revokační zpráva, pokud vznikla.

**Vstupy:** Přesný typ deklarace: DonationPackage?. JSON revocation_package jen Map, jinak null.

**Výstup:** Hodnota pole DonationRevokeResult.revocationPackage.

**Postup:** Vznik a změny: JSON revocation_package jen Map, jinak null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Může chybět i při úspěšném serverovém odvolání.

**Volající a návaznosti:** Ready větev sdílení po odvolání.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-8b5bd52960a8a49f"></a>

### `DonationRevokeResult.reasonCodeIfNull`

**Místní ID:** `FIELD-8b5bd52960a8a49f` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:593–593`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? reasonCodeIfNull;
```

**Účel:** Proč revokační zpráva nevznikla.

**Vstupy:** Přesný typ deklarace: String?. JSON reason_code_if_null přes _str,default null.

**Výstup:** Hodnota pole DonationRevokeResult.reasonCodeIfNull.

**Postup:** Vznik a změny: JSON reason_code_if_null přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není sám důvodem neúspěchu revoke.

**Volající a návaznosti:** Ruční větev, když revocationPackage==null.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-932734e00b6869fb"></a>

### `DonationRevokeResult.donorId`

**Místní ID:** `FIELD-932734e00b6869fb` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:594–594`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? donorId;
```

**Účel:** Identita dárce pro ruční odvolací zprávu.

**Vstupy:** Přesný typ deklarace: String?. JSON donor_id přes _str,default null.

**Výstup:** Hodnota pole DonationRevokeResult.donorId.

**Postup:** Vznik a změny: JSON donor_id přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Bez aktivní identity může chybět; opakovaný revoke nemusí údaje zopakovat.

**Volající a návaznosti:** SelectableText po odvolání.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-fb7292971c41e880"></a>

### `DonationRevokeResult.revocationCode`

**Místní ID:** `FIELD-fb7292971c41e880` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:595–595`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? revocationCode;
```

**Účel:** Kód k ručnímu předání revokace.

**Vstupy:** Přesný typ deklarace: String?. JSON revocation_code přes _str,default null.

**Výstup:** Hodnota pole DonationRevokeResult.revocationCode.

**Postup:** Vznik a změny: JSON revocation_code přes _str,default null.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není trvale zachován v trezoru po úspěšném odvolání, který se jej pokusí smazat.

**Volající a návaznosti:** SelectableText ruční větve.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-2d9bc6e31c176b51"></a>

### `DonationApiClient.dio`

**Místní ID:** `FIELD-2d9bc6e31c176b51` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:22–22`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
final Dio dio;
```

**Účel:** Sdílený autentizovaný transport klienta.

**Vstupy:** Přesný typ deklarace: Dio. Required Dio od injection nebo náhrady.

**Výstup:** Hodnota pole DonationApiClient.dio.

**Postup:** Vznik a změny: Required Dio od injection nebo náhrady.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Klient sám nepřidává vlastní snapshot účtu.

**Volající a návaznosti:** Všechny HTTP metody klienta.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-34c42c95c80d9bf8"></a>

### `DonationApiClient.statusPath`

**Místní ID:** `FIELD-34c42c95c80d9bf8` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:24–24`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
static const statusPath = '/api/v1/donation/status';
```

**Účel:** Pevná mobilní cesta operace status.

**Vstupy:** Přesný typ deklarace: odvozený. Const /api/v1/donation/status.

**Výstup:** Hodnota pole DonationApiClient.statusPath.

**Postup:** Vznik a změny: Const /api/v1/donation/status.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Samotná hodnota nic nevolá a neověřuje dostupnost endpointu.

**Volající a návaznosti:** Příslušné HTTP metody DonationApiClient.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-f1b303c467d54144"></a>

### `DonationApiClient.settingsPath`

**Místní ID:** `FIELD-f1b303c467d54144` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:25–25`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
static const settingsPath = '/api/v1/donation/settings';
```

**Účel:** Pevná mobilní cesta operace settings.

**Vstupy:** Přesný typ deklarace: odvozený. Const /api/v1/donation/settings.

**Výstup:** Hodnota pole DonationApiClient.settingsPath.

**Postup:** Vznik a změny: Const /api/v1/donation/settings.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Samotná hodnota nic nevolá a neověřuje dostupnost endpointu.

**Volající a návaznosti:** Příslušné HTTP metody DonationApiClient.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-efd2836994b688cd"></a>

### `DonationApiClient.previewPath`

**Místní ID:** `FIELD-efd2836994b688cd` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:26–26`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
static const previewPath = '/api/v1/donation/preview';
```

**Účel:** Pevná mobilní cesta operace preview.

**Vstupy:** Přesný typ deklarace: odvozený. Const /api/v1/donation/preview.

**Výstup:** Hodnota pole DonationApiClient.previewPath.

**Postup:** Vznik a změny: Const /api/v1/donation/preview.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Samotná hodnota nic nevolá a neověřuje dostupnost endpointu.

**Volající a návaznosti:** Příslušné HTTP metody DonationApiClient.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-3ef52242066688a2"></a>

### `DonationApiClient.enablePath`

**Místní ID:** `FIELD-3ef52242066688a2` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:27–27`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
static const enablePath = '/api/v1/donation/enable';
```

**Účel:** Pevná mobilní cesta operace enable.

**Vstupy:** Přesný typ deklarace: odvozený. Const /api/v1/donation/enable.

**Výstup:** Hodnota pole DonationApiClient.enablePath.

**Postup:** Vznik a změny: Const /api/v1/donation/enable.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Samotná hodnota nic nevolá a neověřuje dostupnost endpointu.

**Volající a návaznosti:** Příslušné HTTP metody DonationApiClient.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-0bfc84029132e67f"></a>

### `DonationApiClient.disablePath`

**Místní ID:** `FIELD-0bfc84029132e67f` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:28–28`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
static const disablePath = '/api/v1/donation/disable';
```

**Účel:** Pevná mobilní cesta operace disable.

**Vstupy:** Přesný typ deklarace: odvozený. Const /api/v1/donation/disable.

**Výstup:** Hodnota pole DonationApiClient.disablePath.

**Postup:** Vznik a změny: Const /api/v1/donation/disable.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Samotná hodnota nic nevolá a neověřuje dostupnost endpointu.

**Volající a návaznosti:** Příslušné HTTP metody DonationApiClient.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-d20d97cef94d1961"></a>

### `DonationApiClient.packagesPath`

**Místní ID:** `FIELD-d20d97cef94d1961` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:29–29`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
static const packagesPath = '/api/v1/donation/packages';
```

**Účel:** Pevná mobilní cesta operace packages.

**Vstupy:** Přesný typ deklarace: odvozený. Const /api/v1/donation/packages.

**Výstup:** Hodnota pole DonationApiClient.packagesPath.

**Postup:** Vznik a změny: Const /api/v1/donation/packages.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Samotná hodnota nic nevolá a neověřuje dostupnost endpointu.

**Volající a návaznosti:** Příslušné HTTP metody DonationApiClient.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-a7b08739b880f609"></a>

### `DonationApiClient.revokePath`

**Místní ID:** `FIELD-a7b08739b880f609` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:30–30`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
static const revokePath = '/api/v1/donation/revoke';
```

**Účel:** Pevná mobilní cesta operace revoke.

**Vstupy:** Přesný typ deklarace: odvozený. Const /api/v1/donation/revoke.

**Výstup:** Hodnota pole DonationApiClient.revokePath.

**Postup:** Vznik a změny: Const /api/v1/donation/revoke.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Samotná hodnota nic nevolá a neověřuje dostupnost endpointu.

**Volající a návaznosti:** Příslušné HTTP metody DonationApiClient.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-eb55c92201335df2"></a>

### `DonationApiClient.previewTimeout`

**Místní ID:** `FIELD-eb55c92201335df2` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:40–41`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
  static const previewTimeout = Duration(seconds: 30);
```

**Účel:** Doba send a receive timeout náhledu.

**Vstupy:** Přesný typ deklarace: odvozený. Konstanta Duration 30 sekund.

**Výstup:** Hodnota pole DonationApiClient.previewTimeout.

**Postup:** Vznik a změny: Konstanta Duration 30 sekund.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není celkový klinický nebo serverový časový limit.

**Volající a návaznosti:** DonationApiClient.preview Options.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-767a610fce5f7168"></a>

### `DonationApiClient.downloadTimeout`

**Místní ID:** `FIELD-767a610fce5f7168` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:43–44`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
  static const downloadTimeout = Duration(minutes: 3);
```

**Účel:** Receive timeout stažení bajtů.

**Vstupy:** Přesný typ deklarace: odvozený. Konstanta Duration 3 minuty.

**Výstup:** Hodnota pole DonationApiClient.downloadTimeout.

**Postup:** Vznik a změny: Konstanta Duration 3 minuty.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není limit velikosti nebo potvrzení dokončení zápisu.

**Volající a návaznosti:** DonationApiClient.downloadPackage Options.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-a0b7ab6b21e62a92"></a>

### `DonationFile.bytes`

**Místní ID:** `FIELD-a0b7ab6b21e62a92` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:237–237`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
final List<int> bytes;
```

**Účel:** Stažené bajty pro místní zápis.

**Vstupy:** Přesný typ deklarace: List\<int>. Required List\<int>; download null tělo nahradí[].

**Výstup:** Hodnota pole DonationFile.bytes.

**Postup:** Vznik a změny: Required List\<int>; download null tělo nahradí[].

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Final není kopie ani kontrola šifrování/hash/velikosti.

**Volající a návaznosti:** Cubit writeAsBytes.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-540e4d76cf6e8d7b"></a>

### `DonationFile.fileName`

**Místní ID:** `FIELD-540e4d76cf6e8d7b` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:238–238`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
final String fileName;
```

**Účel:** Sanitizované nebo náhradní jméno místního exportu.

**Vstupy:** Přesný typ deklarace: String. Required String z fileNameFrom.

**Výstup:** Hodnota pole DonationFile.fileName.

**Postup:** Vznik a změny: Required String z fileNameFrom.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není zajištěna jedinečnost názvu.

**Volající a návaznosti:** Cubit sestavení cesty.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-f4f4d0bf64ee4f79"></a>

### `DonationApiChyba.statusCode`

**Místní ID:** `FIELD-f4f4d0bf64ee4f79` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:278–278`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
final int? statusCode;
```

**Účel:** HTTP status zachycené odpovědi.

**Vstupy:** Přesný typ deklarace: int?. Nullable z Dio response nebo konstruktoru.

**Výstup:** Hodnota pole DonationApiChyba.statusCode.

**Postup:** Vznik a změny: Nullable z Dio response nebo konstruktoru.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Null pokrývá i jinou než Dio výjimku.

**Volající a návaznosti:** nenalezeno a kodDuvodu.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-fb1077e7166ceace"></a>

### `DonationApiChyba.code`

**Místní ID:** `FIELD-fb1077e7166ceace` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:279–279`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
final String? code;
```

**Účel:** Obecný kód chyby nebo místní spojeni.

**Vstupy:** Přesný typ deklarace: String?. Nullable z error/detail/root nebo konstruktoru.

**Výstup:** Hodnota pole DonationApiChyba.code.

**Postup:** Vznik a změny: Nullable z error/detail/root nebo konstruktoru.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** donation_unavailable sám nedává konkrétní příčinu.

**Volající a návaznosti:** kodDuvodu až po reasonCode.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-89a9b199d6f44ecf"></a>

### `DonationApiChyba.reasonCode`

**Místní ID:** `FIELD-89a9b199d6f44ecf` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:280–280`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
final String? reasonCode;
```

**Účel:** Konkrétní serverový důvod před obecnou chybou.

**Vstupy:** Přesný typ deklarace: String?. Nullable první reason_code v podporovaných obálkách.

**Výstup:** Hodnota pole DonationApiChyba.reasonCode.

**Postup:** Vznik a změny: Nullable první reason_code v podporovaných obálkách.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Při status 404/proStav má přednost server_unsupported.

**Volající a návaznosti:** kodDuvodu.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-55b58dadddb4421b"></a>

### `kDonationCycleConsentPurpose`

**Místní ID:** `FIELD-55b58dadddb4421b` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:48–50`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
const String kDonationCycleConsentPurpose = 'data_donation_cycle';
```

**Účel:** Pojmenuje samostatný účel souhlasu pro volitelnou kategorii cyklu.

**Vstupy:** Const String data_donation_cycle.

**Výstup:** String data_donation_cycle.

**Postup:** Používá se jako klíč textu/verze a argument grant; samotná konstanta souhlas neuděluje.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Přítomnost textu v mapě není sama právní schválení nebo doklad serverového zápisu souhlasu.

**Volající a návaznosti:** _DarovaniPruvodcePageState._textCyklu a _zapnout.

**Čas a souběh:** Compile-time konstanta; bez vlastního asynchronního účinku.

<a id="field-87ff2bc355218516"></a>

### `kDonationCycleCategory`

**Místní ID:** `FIELD-87ff2bc355218516` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:52–53`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
const String kDonationCycleCategory = 'cycle';
```

**Účel:** Pojmenuje kategorii vyžadující zvláštní průchod souhlasem.

**Vstupy:** Const String cycle.

**Výstup:** String cycle.

**Postup:** Stejný klíč porovnává katalog, výběr a podmíněný grant v průvodci; editor jej smí podle uložené volby nabídnout k vypnutí.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Samotný klíč nedokládá sběr menstruačních dat, přítomnost serverového katalogu ani skutečný souhlas.

**Volající a návaznosti:** Průvodce _katalog/_zmenKategorii/_nactiStav/_zapnout a editor kategorií.

**Čas a souběh:** Compile-time konstanta; stav souhlasu a UI kroky spravují callery.

<a id="field-f4caa987da88bd66"></a>

### `kDonationWizardInterval`

**Místní ID:** `FIELD-f4caa987da88bd66` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:55–57`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
const int kDonationWizardInterval = 1;
```

**Účel:** Určí nový průvodcovský fallback jednoho dne po načtení stavu.

**Vstupy:** Const int 1; jednotka den pro payload interval_days.

**Výstup:** int 1.

**Postup:** Průvodce zachová platný uložený 1/7/30, jinak zvolí tuto hodnotu. Obecný kDonationDefaultInterval má od RUN8 B8-M (5. 11. 2026) také hodnotu 1 (dřív 7); je to samostatná konstanta modelového getteru, editoru a počáteční hodnoty průvodce před GET.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Komentář o denním serverovém odesílání není důkaz scheduleru nebo aktuální instalace. Neslibuje přepis stávající uložené preference.

**Volající a návaznosti:** _DarovaniPruvodcePageState._nactiStav.

**Čas a souběh:** Compile-time konstanta; neobsahuje timer ani vlastní plánování.

<a id="field-5138f9039e4e1dfa"></a>

### `DonationSettings.contactOptIn`

**Místní ID:** `FIELD-5138f9039e4e1dfa` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:260–262`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final bool? contactOptIn;
```

**Účel:** Nullable příznak volitelného kontaktu.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: bool?. Factory přijme jen skutečný bool; při chybějící hodnotě null.

**Výstup:** Hodnota DonationSettings.contactOptIn; field se nepočítá jako další funkční raw definice.

**Postup:** Factory přijme jen skutečný bool; při chybějící hodnotě null.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Null řídí skrytí nepodporované volby, false je známé vypnutí. Nenull flag sám nedokládá odeslaný e-mail.

**Volající a návaznosti:** DonationStatus.fromJson, KontaktVolby přes rodiče, průvodcovy capability a editor nastavení.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-dda7c017af55cc78"></a>

### `DonationSettings.contactEmail`

**Místní ID:** `FIELD-dda7c017af55cc78` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:263–263`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? contactEmail;
```

**Účel:** Kontaktní text přijatý v nastavení.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: String?. Factory použije _str: String ponechá bez trim, num převede, prázdný String→null.

**Výstup:** Hodnota DonationSettings.contactEmail; field se nepočítá jako další funkční raw definice.

**Postup:** Factory použije _str: String ponechá bez trim, num převede, prázdný String→null.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Neověří formát ani vlastnictví; modelové false kontakt tuto hodnotu samo nevymaže. Jde o potenciálně identifikující údaj.

**Volající a návaznosti:** DonationStatus fallback, místní formuláře e-mailu a stavový popisek kontaktu.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-73c6215d2fc21bae"></a>

### `DonationSettings.shareHousehold`

**Místní ID:** `FIELD-73c6215d2fc21bae` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:265–266`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final bool? shareHousehold;
```

**Účel:** Nullable volba označení společné domácnosti.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: bool?. Jen _bool; null zachová neznámou podporu.

**Výstup:** Hodnota DonationSettings.shareHousehold; field se nepočítá jako další funkční raw definice.

**Postup:** Jen _bool; null zachová neznámou podporu.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Mobil zde nevytváří ani neověřuje společný identifikátor domácnosti; false/null mají odlišné UI důsledky.

**Volající a návaznosti:** Průvodce a editor volby domácnosti; hlavní stavový popisek.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-f87db31eb2a305ee"></a>

### `DonationPackage.sentAt`

**Místní ID:** `FIELD-f87db31eb2a305ee` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:352–354`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final DateTime? sentAt;
```

**Účel:** Časová značka odeslání uvedená serverem.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: DateTime?. sent_at přes _date, pouze parsovatelný text→DateTime.

**Výstup:** Hodnota DonationPackage.sentAt; field se nepočítá jako další funkční raw definice.

**Postup:** sent_at přes _date, pouze parsovatelný text→DateTime.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Bez kontroly stáří, budoucnosti nebo příjemce. JeOdeslan nově připouští také status sent bez timestampu; samotná datumová řádka se bez času nezobrazí. Není to downloadedAt.

**Volající a návaznosti:** DonationPackage.jeOdeslan a karta balíčku; zjistitOdvolaniPredVymazem čte sentAt přímo v jiné podmínce.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-5c5de2bacab68934"></a>

### `DonationPackage.sendError`

**Místní ID:** `FIELD-5c5de2bacab68934` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:356–357`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final String? sendError;
```

**Účel:** Důvod posledního neúspěšného odesílacího pokusu podle odpovědi.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: String?. send_error přes _str.

**Výstup:** Hodnota DonationPackage.sendError; field se nepočítá jako další funkční raw definice.

**Postup:** send_error přes _str.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Neobsahuje počet pokusů nebo nezávislou diagnostiku schránky; neznámý kód může zobrazit fallback.

**Volající a návaznosti:** Karta jej zobrazí jen při sentAt==null a nenull sendError.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-b11ecdab96279c4a"></a>

### `DonationStatus.dropboxConfigured`

**Místní ID:** `FIELD-b11ecdab96279c4a` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:450–453`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final bool? dropboxConfigured;
```

**Účel:** Serverem uvedená schopnost přijímací schránky.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: bool?. dropbox_configured přes _bool, jinak null.

**Výstup:** Hodnota DonationStatus.dropboxConfigured; field se nepočítá jako další funkční raw definice.

**Postup:** dropbox_configured přes _bool, jinak null.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Není skutečným URL, tajemstvím ani živým síťovým testem. null se v některých UI větvích mění na false.

**Volající a návaznosti:** odesilaAutomaticky, hlavní karta a oba revokační UI postupy.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-ea4560daa1f48ae2"></a>

### `DonationStatus.lastSentAt`

**Místní ID:** `FIELD-ea4560daa1f48ae2` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:455–458`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final DateTime? lastSentAt;
```

**Účel:** Čas posledního odeslání uvedený v hlavním statusu.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: DateTime?. last_sent_at přes _date.

**Výstup:** Hodnota DonationStatus.lastSentAt; field se nepočítá jako další funkční raw definice.

**Postup:** last_sent_at přes _date.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Null může být chybějící údaj; neprokazuje denní plán ani stav všech balíčků a příjemců.

**Volající a návaznosti:** Hlavní karta statusu formátuje místní datum, když odesilaAutomaticky==true.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-8d24e437ce30ff5d"></a>

### `DonationSendResult.status`

**Místní ID:** `FIELD-8d24e437ce30ff5d` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:612–613`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final String? status;
```

**Účel:** Text odpovědi samostatného send požadavku.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: String?. _str přijímá neprázdný String nebo num.toString, jinak null.

**Výstup:** Hodnota DonationSendResult.status; field se nepočítá jako další funkční raw definice.

**Postup:** _str přijímá neprázdný String nebo num.toString, jinak null.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Není lokálně vynucen enum sent/already_sent; všechny ostatní hodnoty mají uzDrive=false.

**Volající a návaznosti:** DonationSendResult.uzDrive, textOdeslani a send snackbar větve.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-11eaab11ee86be90"></a>

### `DonationSendResult.sentAt`

**Místní ID:** `FIELD-11eaab11ee86be90` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:614–614`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final DateTime? sentAt;
```

**Účel:** Čas v odpovědi send požadavku.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: DateTime?. sent_at přes _date.

**Výstup:** Hodnota DonationSendResult.sentAt; field se nepočítá jako další funkční raw definice.

**Postup:** sent_at přes _date.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Čas není povinný a metoda nekontroluje jeho soulad se status ani konkrétním balíčkem.

**Volající a návaznosti:** Přenos odpovědi do výsledku Cubitu; obecný úspěšný UI popisek jeho přítomnost nevyžaduje.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-e1dde37b826b5120"></a>

### `DonationRevocationSendResult.revocation`

**Místní ID:** `FIELD-e1dde37b826b5120` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:654–655`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final DonationSendResult? revocation;
```

**Účel:** Uchová přítomný model odvolací zprávy, nebo neznámou/neudanou zprávu.

**Vstupy:** DonationSendResult? z přímého konstruktoru nebo vnořeného/kompatibilního plochého JSON.

**Výstup:** Nullable referenci na DonationSendResult.

**Postup:** Factory dává mapovému revocation přednost; explicitně přítomný ne-map klíč dává null. Jinak může přijmout plochý status.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Nenull může mít null/neznámý status. Null nesmí být prezentováno jako prokázané odeslání.

**Volající a návaznosti:** odeslano a textOdeslaniOdvolani.

**Čas a souběh:** Final reference jediné odpovědi, bez živé obnovy.

<a id="field-f17b7b2b87772e28"></a>

### `DonationRevocationSendResult.reasonCodeIfNull`

**Místní ID:** `FIELD-f17b7b2b87772e28` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:656–656`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? reasonCodeIfNull;
```

**Účel:** Uchová serverem uvedený důvod chybějící revokační zprávy.

**Vstupy:** String?; JSON reason_code_if_null přes _str.

**Výstup:** String nebo null.

**Postup:** Tolerantně převezme neprázdný text nebo číselnou hodnotu převedenou na text.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Neznámý kód není lokálně odmítnutý; null není automaticky ok. Neověřuje konzistenci s přítomnou revocation.

**Volající a návaznosti:** textOdeslaniOdvolani při revocation==null a textDuvodu.

**Čas a souběh:** Final pole jednoho snímku; žádný další dotaz.

<a id="field-530eb7aed1c496a8"></a>

### `DonationRevocationSendResult.dropsDeleted`

**Místní ID:** `FIELD-530eb7aed1c496a8` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:657–657`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final int? dropsDeleted;
```

**Účel:** Uchová počet serverem uvedených odstraněných položek ve schránkovém úklidu.

**Vstupy:** int?; JSON drops_deleted přes _int; jednotka počet položek.

**Výstup:** int nebo null; čitelná 0 zůstává 0.

**Postup:** Přímý konstruktor přijme hodnotu, factory použije tolerantní číselný převod _int.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Chybějící či nečitelný počet zůstává neznámý. Neověřuje nezápornost, fyzické kopie ani úplnost serverového úklidu. Double NaN/nekonečno nemá vlastní ochranu round.

**Volající a návaznosti:** maPocty a textOdeslaniOdvolani; při null ukazuje dílčí otazník.

**Čas a souběh:** Final pole jedné odpovědi, bez odhadu budoucího výsledku.

<a id="field-0caa6dc536f93f5e"></a>

### `DonationRevocationSendResult.dropsNotFound`

**Místní ID:** `FIELD-0caa6dc536f93f5e` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:658–658`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final int? dropsNotFound;
```

**Účel:** Uchová počet serverem uvedených nenalezených položek ve schránkovém úklidu.

**Vstupy:** int?; JSON drops_not_found přes _int; jednotka počet položek.

**Výstup:** int nebo null; čitelná 0 zůstává 0.

**Postup:** Přímý konstruktor přijme hodnotu, factory použije tolerantní číselný převod _int.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Chybějící či nečitelný počet zůstává neznámý. Neověřuje nezápornost, fyzické kopie ani úplnost serverového úklidu. Double NaN/nekonečno nemá vlastní ochranu round.

**Volající a návaznosti:** maPocty a textOdeslaniOdvolani; při null ukazuje dílčí otazník.

**Čas a souběh:** Final pole jedné odpovědi, bez odhadu budoucího výsledku.

<a id="field-d2ff09ec324d6fdd"></a>

### `DonationRevocationSendResult.dropsFailed`

**Místní ID:** `FIELD-d2ff09ec324d6fdd` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:659–659`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final int? dropsFailed;
```

**Účel:** Uchová počet serverem uvedených neúspěšných odstranění ve schránkovém úklidu.

**Vstupy:** int?; JSON drops_failed přes _int; jednotka počet položek.

**Výstup:** int nebo null; čitelná 0 zůstává 0.

**Postup:** Přímý konstruktor přijme hodnotu, factory použije tolerantní číselný převod _int.

**Vedlejší účinky:** Pouze čtení nebo vytvoření hodnot v paměti; žádné HTTP, DB, soubor, souhlas nebo sdílení.

**Chyby a meze:** Chybějící či nečitelný počet zůstává neznámý. Neověřuje nezápornost, fyzické kopie ani úplnost serverového úklidu. Double NaN/nekonečno nemá vlastní ochranu round.

**Volající a návaznosti:** maPocty a textOdeslaniOdvolani; při null ukazuje dílčí otazník.

**Čas a souběh:** Final pole jedné odpovědi, bez odhadu budoucího výsledku.

<a id="field-ba757bd766d74ae3"></a>

### `DonationDocument.id`

**Místní ID:** `FIELD-ba757bd766d74ae3` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:682–682`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String id;
```

**Účel:** Textová identita položky dokumentu.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: String. Required String při přímém konstruktoru; factory _str(id) nebo ?.

**Výstup:** Hodnota DonationDocument.id; field se nepočítá jako další funkční raw definice.

**Postup:** Required String při přímém konstruktoru; factory _str(id) nebo ?.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Nemá validaci formátu nebo jedinečnosti; dvě náhrady ? nejsou dvě ověřené unikátní identity.

**Volající a návaznosti:** Dokumentový seznam používá id také v klíči ExpansionTile.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-27d36ada34b94bbe"></a>

### `DonationDocument.title`

**Místní ID:** `FIELD-27d36ada34b94bbe` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:683–683`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String title;
```

**Účel:** Nadpis jedné položky dokumentu.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: String. Required String; JSON title přes _str, jinak id přes _str, jinak ?.

**Výstup:** Hodnota DonationDocument.title; field se nepočítá jako další funkční raw definice.

**Postup:** Required String; JSON title přes _str, jinak id přes _str, jinak ?.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Required nevylučuje prázdný přímý argument. Titul neověřuje právní význam ani jazyk těla.

**Volající a návaznosti:** DarovaniDokumentyPage ExpansionTile.title.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-70be5aac470e933d"></a>

### `DonationDocument.bodyMarkdown`

**Místní ID:** `FIELD-70be5aac470e933d` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:684–684`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String bodyMarkdown;
```

**Účel:** Text dokumentu určený jednoduchému rendereru.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: String. Required String; factory přijme pouze String body_markdown, jinak prázdný text.

**Výstup:** Hodnota DonationDocument.bodyMarkdown; field se nepočítá jako další funkční raw definice.

**Postup:** Required String; factory přijme pouze String body_markdown, jinak prázdný text.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Model nevaliduje Markdown ani právní text. Jiný typ těla může beze zvláštní chyby skončit prázdným obsahem.

**Volající a návaznosti:** ProstyMarkdown přes dokumentovou stránku; renderer má vlastní podmnožinu syntaxe.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-8a36e498afca47f7"></a>

### `DonationDocuments.status`

**Místní ID:** `FIELD-8a36e498afca47f7` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:707–709`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
  final String? status;
```

**Účel:** Označení celého seznamu jako návrhu či approved.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: String?. JSON status přes _str; default null.

**Výstup:** Hodnota DonationDocuments.status; field se nepočítá jako další funkční raw definice.

**Postup:** JSON status přes _str; default null.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Jen přesně approved vypne jeNavrh. Samotné slovo není právním dokladem.

**Volající a návaznosti:** DonationDocuments.jeNavrh. Varovný dokumentový pruh aplikace od RUN10 (13. 11. 2026) nezobrazuje.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-a78872ff880b1c2b"></a>

### `DonationDocuments.version`

**Místní ID:** `FIELD-a78872ff880b1c2b` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:710–710`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final String? version;
```

**Účel:** Verze dokumentové obálky, pokud byla uvedena.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: String?. version přes _str; default null.

**Výstup:** Hodnota DonationDocuments.version; field se nepočítá jako další funkční raw definice.

**Postup:** version přes _str; default null.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Není automaticky verzí účelu souhlasu, hashem ani dokladem schválení.

**Volající a návaznosti:** DarovaniDokumentyPage zobrazuje verzi pouze při nenull hodnotě.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-26fe2f76d479fcdf"></a>

### `DonationDocuments.documents`

**Místní ID:** `FIELD-26fe2f76d479fcdf` · **Zdroj:** `mobile/lib/data/models/donation_models.dart:711–711`

**SHA-256 zdroje:** `e05fafd790caba92b8b9726c9ff709f2fb52fda5d19aa9df6048755e531d3ea0`.

```dart
final List<DonationDocument> documents;
```

**Účel:** Seznam přečtených položek dokumentů.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: List\<DonationDocument>. Default const []; factory vytvoří nový seznam z Map položek _list(documents).

**Výstup:** Hodnota DonationDocuments.documents; field se nepočítá jako další funkční raw definice.

**Postup:** Default const []; factory vytvoří nový seznam z Map položek _list(documents).

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Přímý konstruktor seznam nekopíruje do hloubky. Prázdný výsledek může znamenat chybný/chybějící tvar, ne ověřenou absenci serverových dokumentů.

**Volající a návaznosti:** Dokumentová stránka rozbaluje karty nebo ukáže prázdnou větu.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-79d8c5679f45ca5b"></a>

### `DonationApiClient.revocationSendPath`

**Místní ID:** `FIELD-79d8c5679f45ca5b` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:32–33`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
  static const revocationSendPath = '/api/v1/donation/revocation/send';
```

**Účel:** Pevná cesta samostatného odeslání revokační zprávy.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: String. Const String /api/v1/donation/revocation/send.

**Výstup:** Hodnota DonationApiClient.revocationSendPath; field se nepočítá jako další funkční raw definice.

**Postup:** Const String /api/v1/donation/revocation/send.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Konstanta neprokazuje dostupnost endpointu ani skutečný serverový host.

**Volající a návaznosti:** DonationApiClient.sendRevocation.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-d5ec064d5d64b626"></a>

### `DonationApiClient.documentsPath`

**Místní ID:** `FIELD-d5ec064d5d64b626` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:34–34`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
static const documentsPath = '/api/v1/donation/documents';
```

**Účel:** Pevná cesta získání dokumentové obálky.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: String. Const String /api/v1/donation/documents.

**Výstup:** Hodnota DonationApiClient.documentsPath; field se nepočítá jako další funkční raw definice.

**Postup:** Const String /api/v1/donation/documents.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Konstanta neřeší autorizaci, vypnuté darování ani skutečnou podporu serveru.

**Volající a návaznosti:** DonationApiClient.getDocuments s query lang.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.

<a id="field-52d31bca80f03dc3"></a>

### `DonationApiClient.sendTimeout`

**Místní ID:** `FIELD-52d31bca80f03dc3` · **Zdroj:** `mobile/lib/data/remote/donation_api_client.dart:36–38`

**SHA-256 zdroje:** `584a1a4daf008870ad347645f456aeb67de646f11599349e84c63b098971bbc5`.

```dart
  static const sendTimeout = Duration(seconds: 90);
```

**Účel:** Lokální timeout nastavený u obou send požadavků.

**Vstupy:** Přesný deklarovaný nebo z initializeru vyložený typ: Duration. Const Duration(seconds:90); jednotka 90 sekund.

**Výstup:** Hodnota DonationApiClient.sendTimeout; field se nepočítá jako další funkční raw definice.

**Postup:** Const Duration(seconds:90); jednotka 90 sekund.

**Vedlejší účinky:** Pole samo neprovádí I/O; mění či čte je teprve uvedený constructor/factory/helper.

**Chyby a meze:** Použije se zvlášť jako sendTimeout a receiveTimeout. Nejde o jediný celkový limit celé UI akce, connect timeout ani následné nacti.

**Volající a návaznosti:** sendPackage a sendRevocation Options.

**Čas a souběh:** Instance field je final reference předaného modelu; statická cesta/Duration je const. Objekt je snímek, nikoli živá synchronizace.