# Nastavení aktivního inzulinu: úplná reference obrazovky

[Reference](../README.md) · [Tok a stavy](../../technika/iob-nastaveni-obrazovka.md) · [Návod](../../uzivatel/nastaveni-iob.md)

Všech 62 symbolů včetně dlaždice, editoru, dialogů a skupiny voleb. Vybrané původní metody vykonány s výslovnými nosiči; úplné vizuální stromy a dialogové buildery staticky.

**Vzhled podle stavu aplikace:** Ve vydaném APK 1.44.0+58 (nainstalováno 6. 11. 2026) už existuje volba Tmavý / Světlý / Podle systému, ale rámeček varování na obrazovce aktivního inzulinu používá barvy zadané přímo v kódu, stejné v obou režimech. V repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026, bere rámeček barvy z tématu (commity `481c51fa1`). Jantarový rámeček a podklad mají tokeny `SemanticColors.iobVarovaniJantar` a `iobVarovaniJantarPodklad` se stejnou hodnotou, v obou režimech. Výpočet dávky, vstupy, zaokrouhlení, jednotky, výchozí hodnoty ani texty hodnot se tím nemění; jde jen o vzhled. Repozitář hlídá test [`mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-cea14343a4a14d47) (v `lib/` mimo téma žádné barvy natvrdo kromě zdůvodněných výjimek); tato dokumentace ho nespouštěla a vzhled na telefonu neověřovala.

## Modul `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart`

<a id="symbol-aa5b87fec5c30d3d"></a>
### `IobNastaveniTile`

**ID:** `SYMBOL-aa5b87fec5c30d3d` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:36`

```dart
class IobNastaveniTile
```

Vstupní dlaždice otevírá pokročilé nastavení aktivního inzulinu ze sekce Inzulín a pera.

**Vstupy, výsledek, účinky a meze:** Bez vlastního stavu a datových zápisů. Vyžaduje dostupné AppLocalizations a Navigator; klíč b7_iob_nastaveni_tile slouží dohledání v UI testech.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-4d3679d069a1b137"></a>
### `IobNastaveniTile.new`

**ID:** `SYMBOL-4d3679d069a1b137` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:38`

```dart
const IobNastaveniTile({super.key})
```

Vytvoří neměnnou vstupní dlaždici.

**Vstupy, výsledek, účinky a meze:** Přijímá pouze volitelný Flutter key; nic nenačítá. Vlastní otevření stránky zajišťuje build/onTap.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-2cee266152e3ce35"></a>
### `IobNastaveniTile.build`

**ID:** `SYMBOL-2cee266152e3ce35` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:42`

```dart
Widget build(BuildContext context)
```

Sestaví lokalizovaný název, podtitulek, ikonu času a šipku přechodu.

**Vstupy, výsledek, účinky a meze:** BuildContext musí obsahovat lokalizace; používá vynucené nenulové čtení. Vrací ListTile, síť ani výpočet nespouští do klepnutí.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-313b1d0a4045c1ed"></a>
### `IobNastaveniTile.build.@onTap:1`

**ID:** `SYMBOL-313b1d0a4045c1ed` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:51`

```dart
()
```

Po klepnutí otevře stránku nastavení IOB.

**Vstupy, výsledek, účinky a meze:** Předá Navigatoru MaterialPageRoute\<void>; Future je výslovně nečekaný a jeho chyba zde není zachycena. Nejde o ukládací operaci.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-692e276230db0550"></a>
### `IobNastaveniTile.build.@onTap:1.@builder:1`

**ID:** `SYMBOL-692e276230db0550` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:53`

```dart
(_)
```

Vytvoří výchozí instanci stránky pro novou route.

**Vstupy, výsledek, účinky a meze:** Ignoruje předaný kontext builderu; vrací const IobNastaveniPage bez injektovaných služeb, a tedy s produkčními závislostmi.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-dd571037b56d8788"></a>
### `IobVolba`

**ID:** `SYMBOL-dd571037b56d8788` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:60`

```dart
enum IobVolba
```

Tři hodnoty rozlišují předvolbu Loop, předvolbu 5 h podle jiného open-source systému pro řízení pumpy a ruční nastavení.

**Vstupy, výsledek, účinky a meze:** Volba určuje rozsah kandidátní tabulky a PUT: předvolby všechny šest podtypů, vlastní pouze vybraný. Převzaté nastavení je metadata serveru, ne čtvrtá enum hodnota.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-9fa003eb38a215c4"></a>
### `formatDobyIob`

**ID:** `SYMBOL-9fa003eb38a215c4` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:63`

```dart
String formatDobyIob(int minut)
```

Převede počet minut na stručnou dobu pro popisek nebo potvrzení.

**Vstupy, výsledek, účinky a meze:** Celé minuty → text h h nebo h h m min pomocí celočíselného dělení a zbytku. Vstupní rozsah nevaliduje; neřeší množné číslo ani další jazykové formáty.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-d6a27db1ad9967b1"></a>
### `formatIobU`

**ID:** `SYMBOL-d6a27db1ad9967b1` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:70`

```dart
String formatIobU(double u, String jazyk)
```

Formátuje modelový příklad aktivního inzulinu na dvě desetinná místa.

**Vstupy, výsledek, účinky a meze:** Množství U a kód jazyka → text bez připojené jednotky. Přesně en používá tečku, jakýkoli jiný kód čárku; nejde o kompletní locale formatter. Výpočet předchází formátování.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-5fafa29aaeee000c"></a>
### `textChybyIob`

**ID:** `SYMBOL-5fafa29aaeee000c` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:76`

```dart
String textChybyIob(
  AppLocalizations l10n,
  String kod, {
  required String subtyp,
  required int diaMin,
})
```

Přeloží známé kódy validace parametrů do lidské hlášky.

**Vstupy, výsledek, účinky a meze:** Používá l10n, podtyp a DIA v minutách; pro vrchol dosadí meze podtypu nebo DIA/2−5. Neznámý kód vrátí doslova. Sama nevaliduje vstup ani neprovádí uložení.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-9223fa6a3821762b"></a>
### `IobNastaveniPage`

**ID:** `SYMBOL-9223fa6a3821762b` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:102`

```dart
class IobNastaveniPage
```

Stránka umožňuje načíst a změnit serverové parametry a nezávisle zobrazit odhad náběhu.

**Vstupy, výsledek, účinky a meze:** Volitelné injekce služby, načtení podtypu pera a analytiky slouží testům. Vlastní editaci a stav drží _IobNastaveniPageState; chybějící injekce zvolí produkční závislosti.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-cd4f3df99125733e"></a>
### `IobNastaveniPage.new`

**ID:** `SYMBOL-cd4f3df99125733e` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:103`

```dart
const IobNastaveniPage({
    super.key,
    this.sluzba,
    this.nactiSubtypPera,
    this.nactiNabeh,
  })
```

Přijme závislosti a identitu widgetu před vytvořením stavu.

**Vstupy, výsledek, účinky a meze:** Žádná injekce není povinná, konstruktor nic nespouští. Chyby getterů se řídí jednotlivými metodami stavu; injektovaný getter pera nemá ochranný catch produkční větve.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-c03cabf4fb93d452"></a>
### `IobNastaveniPage.createState`

**ID:** `SYMBOL-c03cabf4fb93d452` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:119`

```dart
State<IobNastaveniPage> createState()
```

Založí stav jedné otevřené editační stránky.

**Vstupy, výsledek, účinky a meze:** Vrací novou _IobNastaveniPageState; nevrací sdílený stav ani cache. Následný initState spustí dvě samostatná načítání.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-fdffd96c0edbb39a"></a>
### `_IobNastaveniPageState`

**ID:** `SYMBOL-fdffd96c0edbb39a` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:123`

```dart
class _IobNastaveniPageState
```

Vlastní serverovou odpověď, návrh editace, výběr podtypu a příznaky načítání či ukládání.

**Vstupy, výsledek, účinky a meze:** Začíná jako načítající, bez odpovědi, s NovoRapid a volbou Loop 360/75min. Parametry a analytika se načítají odděleně. Stav nemá vlastní sledování generace účtu ani blokaci opakovaného vstupu do _uloz před potvrzením.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-e9ba2b3fbc1accb1"></a>
### `_IobNastaveniPageState._sluzba`

**ID:** `SYMBOL-e9ba2b3fbc1accb1` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:124`

```dart
IobParametryService get _sluzba
```

Vybere službu parametrů pro GET a PUT.

**Vstupy, výsledek, účinky a meze:** Vrátí injektovanou widget.sluzba, jinak globální IobParametryService.instance. Nenastavuje timeout, nečte sama prefs a neověřuje identitu odpovědi.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-612e04d5427dc5f0"></a>
### `_IobNastaveniPageState.initState`

**ID:** `SYMBOL-612e04d5427dc5f0` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:141`

```dart
void initState()
```

Při vytvoření stavu zahájí načtení nastavení a samostatně analýzy náběhu.

**Vstupy, výsledek, účinky a meze:** Po super.initState spouští nečekané _nacti(prvni:true) a _nactiNabeh. Rychlost analytiky neblokuje nastavení; nezachycená chyba _nacti se zde neobsluhuje.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-45cfa5de4cdab847"></a>
### `_IobNastaveniPageState._nactiNabeh`

**ID:** `SYMBOL-45cfa5de4cdab847` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:148`

```dart
Future<void> _nactiNabeh()
```

Načte volitelný analytický výsledek bez blokování vlastní změny parametrů.

**Vstupy, výsledek, účinky a meze:** Injekci čeká bez zdejšího timeoutu. Produkční GET má receive 10s a vnější limit 12s. Výjimka nebo dostupne=false nastaví chybu; po zániku widgetu výsledek nepoužije. Chybu nepropaguje.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-db8f3cecd48abc67"></a>
### `_IobNastaveniPageState._nactiNabeh.@setState:1`

**ID:** `SYMBOL-db8f3cecd48abc67` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:165`

```dart
()
```

Uloží analytickou odpověď a její dostupnost do stavu karty.

**Vstupy, výsledek, účinky a meze:** Při úspěchu může být odhad prázdný; při výjimce odpověď null a chyba true. Nemění parametry IOB, nepřepočítává dávku a nevytváří nabídku aplikace návrhu.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-438a4e625df2fcd0"></a>
### `_IobNastaveniPageState._subtypPera`

**ID:** `SYMBOL-438a4e625df2fcd0` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:171`

```dart
Future<String?> _subtypPera()
```

Pokusí se předvybrat podporovaný podtyp z per uživatele.

**Vstupy, výsledek, účinky a meze:** Injekci vrací přímo. Produkčně čeká seznam nejvýše 10s, vybere první přesně známý podtyp a jinak/null při chybě vrátí null. Pořadí seznamu není volbou posledně použitého pera; fallback NovoRapid drží počáteční stav.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-c07176f0f70cec37"></a>
### `_IobNastaveniPageState._nacti`

**ID:** `SYMBOL-c07176f0f70cec37` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:188`

```dart
Future<void> _nacti({bool prvni = false})
```

Načte serverové nastavení a při prvním otevření také předvýběr pera.

**Vstupy, výsledek, účinky a meze:** Future.wait čeká obě operace; opakování už pero nezjišťuje. Null nastavení ukáže chybu a zablokuje editaci i při existující výpočetní cache. Bez mounted nic nemění. Nemá catch: výjimka injektovaného getteru pera nebo služby může ponechat načítání.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-501a1de045e2f991"></a>
### `_IobNastaveniPageState._nacti.@setState:1`

**ID:** `SYMBOL-501a1de045e2f991` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:191`

```dart
()
```

Při opakování načítání skryje předchozí chybu a zapne indikaci práce.

**Vstupy, výsledek, účinky a meze:** Nastaví _nacitam=true a _chybaNacteni=false. Předchozí odpověď nemusí smazat; zobrazení se řídí načítacím příznakem.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-bd7a370fd87321ba"></a>
### `_IobNastaveniPageState._nacti.@setState:2`

**ID:** `SYMBOL-bd7a370fd87321ba` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:203`

```dart
()
```

Dokončí běžné načtení nebo ukáže nedostupnost serveru.

**Vstupy, výsledek, účinky a meze:** Vypne načítání. Null odpověď nastaví chybu a skončí; jinak uloží odpověď, případný podtyp pera a přebere příslušné hodnoty/předvolbu. Injektovaný neplatný podtyp může narazit na nenulový přístup k tabulce.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-8ab88448164d0288"></a>
### `_IobNastaveniPageState._prevezmiZeServeru`

**ID:** `SYMBOL-8ab88448164d0288` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:217`

```dart
void _prevezmiZeServeru()
```

Přenese uloženou hodnotu vybraného podtypu do ovladačů.

**Vstupy, výsledek, účinky a meze:** Bez odpovědi nic nedělá. Čte DIA/peak z tabulky; metadata pevných předvoleb Loop a 5 h mají přednost před odvozením z čísel. Při chybějícím řádku porovná celou šestici s předvolbami, ostatní metadata včetně prevzato znamenají vlastní.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-bc5548ae8b8a3a43"></a>
### `_IobNastaveniPageState._shodaSPredvolbou`

**ID:** `SYMBOL-bc5548ae8b8a3a43` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:237`

```dart
IobVolba? _shodaSPredvolbou(IobTabulka t)
```

Rozpozná úplnou číselnou shodu tabulky s některou projektovou předvolbou.

**Vstupy, výsledek, účinky a meze:** Nejdříve Loop, potom předvolba 5 h; jinak null. Jde o porovnání všech známých podtypů, nikoli pouze vybraného. Nepřepisuje serverová metadata.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-a5f2ecc2dbcaeeef"></a>
### `_IobNastaveniPageState._prevzato`

**ID:** `SYMBOL-a5f2ecc2dbcaeeef` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:243`

```dart
bool get _prevzato
```

Určí, zda má vybraný podtyp metadata převzaté sady.

**Vstupy, výsledek, účinky a meze:** Vrací true pouze při přesné hodnotě predvolba=prevzato. Chybějící odpověď/řádek znamená false. Používá se pro popisek vlastní volby, ne pro odlišný matematický výpočet.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-e023a6a83e57da10"></a>
### `_IobNastaveniPageState._kandidat`

**ID:** `SYMBOL-e023a6a83e57da10` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:245`

```dart
IobTabulka get _kandidat
```

Sestaví tabulku, kterou má náhled nebo potvrzení posuzovat.

**Vstupy, výsledek, účinky a meze:** Loop i předvolba 5 h vrací svou pevnou šestici. Vlastní vytvoří novou vnější mapu a nový vybraný řádek; ostatní řádky sdílí s odpovědí. Vyžaduje _nastaveni; getter neukládá a nevaliduje.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-017aad1c751525ea"></a>
### `_IobNastaveniPageState._validace`

**ID:** `SYMBOL-017aad1c751525ea` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:263`

```dart
IobValidace get _validace
```

Vyhodnotí kandidáta pro aktuálně vybraný podtyp.

**Vstupy, výsledek, účinky a meze:** Volá validujIobParametr s DIA/peak kandidáta. Neprochází všechny ostatní řádky vlastní tabulky. Výsledek rozlišuje chyby a neblokující varování; plné ověření PUT zůstává serveru.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-157e00fe8950e434"></a>
### `_IobNastaveniPageState._jeZmena`

**ID:** `SYMBOL-157e00fe8950e434` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:272`

```dart
bool get _jeZmena
```

Rozhodne, zda má běžné tlačítko Uložit smysl.

**Vstupy, výsledek, účinky a meze:** Bez nastavení false. Číselný rozdíl kteréhokoli známého řádku znamená true. Při stejných číslech může ještě uložit odlišná metadata Loop nebo předvolby 5 h; pouhé přepnutí na Vlastní bez změny čísel vrátí false.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-524304676c504ebe"></a>
### `_IobNastaveniPageState._peakMaxPosuvniku`

**ID:** `SYMBOL-524304676c504ebe` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:286`

```dart
int get _peakMaxPosuvniku
```

Poskytne horní hranici vrcholu pro právě editovanou DIA.

**Vstupy, výsledek, účinky a meze:** Deleguje _peakMaxPro(_dia). Výsledek je počet minut v kroku 5, nikoli skutečné oříznutí uložených dat; vlastní posun provádí _zmenDia.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-232dcd0ffb63360f"></a>
### `_IobNastaveniPageState._peakMaxPro`

**ID:** `SYMBOL-232dcd0ffb63360f` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:288`

```dart
int _peakMaxPro(int dia)
```

Vypočítá průnik horní meze podtypu a rezervy pod polovinou DIA.

**Vstupy, výsledek, účinky a meze:** Vezme menší z horní hranice podtypu a DIA~/2−5 a sníží na násobek 5. DIA je v minutách, vstupní rozsah nevaliduje. Slouží slideru a automatickému omezení vrcholu při změně DIA.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-35a2b745a2a1e33c"></a>
### `_IobNastaveniPageState._zmenSubtyp`

**ID:** `SYMBOL-35a2b745a2a1e33c` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:296`

```dart
void _zmenSubtyp(String s)
```

Přepne editaci na jiný podtyp a načte jeho uložené hodnoty.

**Vstupy, výsledek, účinky a meze:** Přijímá identifikátor z dropdownu; bez potvrzení opustí rozpracované hodnoty předchozího podtypu. Vlastní kontrolu _ukladam neobsahuje, omezení běžného UI zajišťuje deaktivovaný ovladač.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-29e3eed7dfe3a44b"></a>
### `_IobNastaveniPageState._zmenSubtyp.@setState:1`

**ID:** `SYMBOL-29e3eed7dfe3a44b` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:297`

```dart
()
```

Uloží nový podtyp a obnoví jeho uloženou volbu a posuvníky.

**Vstupy, výsledek, účinky a meze:** Přepíše _subtyp a zavolá _prevezmiZeServeru ve stejném setState. Nevaliduje cizí řetězec a neukládá předchozí návrh.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-1b93a93fd7fcebce"></a>
### `_IobNastaveniPageState._zmenVolbu`

**ID:** `SYMBOL-1b93a93fd7fcebce` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:303`

```dart
void _zmenVolbu(IobVolba v)
```

Změní předvolbu a případně obnoví hodnoty vlastní editace.

**Vstupy, výsledek, účinky a meze:** Při přechodu na Vlastní vždy začne ze serverové tabulky vybraného podtypu. Tím se může zahodit dřívější neuložená vlastní editace; žádný PUT se ještě neprovádí.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-c84caf26412272bc"></a>
### `_IobNastaveniPageState._zmenVolbu.@setState:1`

**ID:** `SYMBOL-c84caf26412272bc` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:304`

```dart
()
```

Zapíše novou enum volbu a u Vlastní znovu přečte uloženou DIA a vrchol.

**Vstupy, výsledek, účinky a meze:** U Loop a předvolby 5 h nechá interní _dia/_peak beze změny, protože náhled používá pevnou kandidátní tabulku. Vyžaduje načtenou odpověď pro Vlastní.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-6b82319d71287580"></a>
### `_IobNastaveniPageState._zmenDia`

**ID:** `SYMBOL-6b82319d71287580` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:315`

```dart
void _zmenDia(double v)
```

Převede pohyb posuvníku na editovanou dobu působení.

**Vstupy, výsledek, účinky a meze:** Double minut zaokrouhlí na nejbližších 15min a případně sníží vrchol na novou horní mez. Samotná metoda neořezává DIA do 240–540; běžný slider rozsah omezuje.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-cc984c9b72293e17"></a>
### `_IobNastaveniPageState._zmenDia.@setState:1`

**ID:** `SYMBOL-cc984c9b72293e17` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:316`

```dart
()
```

Provede společnou změnu DIA a vrcholu při zkrácení křivky.

**Vstupy, výsledek, účinky a meze:** Používá round(v/15)*15. Vrchol upraví pouze dolů, pokud je nad _peakMaxPosuvniku; spodní hranici a ostatní řádky nemění.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-56a924e93c3e1266"></a>
### `_IobNastaveniPageState._zmenPeak`

**ID:** `SYMBOL-56a924e93c3e1266` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:323`

```dart
void _zmenPeak(double v)
```

Převede pohyb druhého posuvníku na vrchol křivky.

**Vstupy, výsledek, účinky a meze:** Zaokrouhlí minuty na krok5, sama neořezává rozsah ani rezervu A5. Validátor následně rozhodne, zda lze návrh uložit.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-8f03635d46662151"></a>
### `_IobNastaveniPageState._zmenPeak.@setState:1`

**ID:** `SYMBOL-8f03635d46662151` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:324`

```dart
()
```

Zapíše vrchol po zaokrouhlení na násobek pěti minut.

**Vstupy, výsledek, účinky a meze:** Mění pouze _peak; množství inzulinu, DIA a serverová tabulka zůstávají beze změny.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-f3d3c4f70fb817cc"></a>
### `_IobNastaveniPageState._jazyk`

**ID:** `SYMBOL-f3d3c4f70fb817cc` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:329`

```dart
String get _jazyk
```

Získá jazyk pro textové formátování čísel příkladu.

**Vstupy, výsledek, účinky a meze:** Vrací languageCode z Localizations.localeOf(context). Nepřidává vlastní fallback při chybějícím lokalizačním prostředí.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-2ef7f07eb4b30ed4"></a>
### `_IobNastaveniPageState._priklad`

**ID:** `SYMBOL-2ef7f07eb4b30ed4` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:331`

```dart
String _priklad(IobTabulka t, int minut)
```

Spočítá a naformátuje syntetický IOB pro porovnání sady.

**Vstupy, výsledek, účinky a meze:** Pro právě vybraný podtyp a dávku 4U volá původní IobCalculator.prikladIob s předanou tabulkou a stářím minut. Vrací dvě desetinná místa podle jazyka, nikoli aktuální pacientské IOB.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-d21c89d7d6cc5077"></a>
### `_IobNastaveniPageState._popisHodnot`

**ID:** `SYMBOL-d21c89d7d6cc5077` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:341`

```dart
String _popisHodnot(IobTabulka t)
```

Vytvoří popis DIA a vrcholu vybraného podtypu pro potvrzení.

**Vstupy, výsledek, účinky a meze:** Vrací dobu ve h/min a vrchol v min oddělené lomítkem. Očekává úplný řádek tabulky a nedoplňuje náhradní hodnoty.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-b89c147fd1e08a76"></a>
### `_IobNastaveniPageState._potvrd`

**ID:** `SYMBOL-b89c147fd1e08a76` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:346`

```dart
Future<bool> _potvrd(IobTabulka po)
```

Před odesláním ukáže rozdíly parametrů a dopad na syntetický příklad 4U.

**Vstupy, výsledek, účinky a meze:** Porovná všech šest podtypů. Pokud se liší jen metadata, zobrazí alespoň vybraný řádek se stejnými čísly. Příklady za 120/180min jsou pro aktuálně vybraný podtyp. Čeká na dialog; true potvrzuje, false/null ruší. Sama nic neukládá a nezapíná _ukladam.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="ui-db5a371519790507"></a>
**Otevření dialogu `UI-db5a371519790507`** (`showDialog<bool>`, `iob_nastaveni_page.dart:375`, vlastník `_IobNastaveniPageState._potvrd`): Potvrzení změny nastavení IOB (`showDialog<bool>`): seznam změn, nebo jedna obecná věta o změně, ukázkový řádek s názvem a příkladem a poznámka o platnosti. „Zrušit“ vrátí `false` a nic se neuloží, „Potvrdit“ `true` pokračuje k uložení. Dialog jen zobrazuje; hodnoty ani výpočet IOB se tu nehodnotí (DK11).

<a id="symbol-5b5020a034b6c7f4"></a>
### `_IobNastaveniPageState._potvrd.@builder:1`

**ID:** `SYMBOL-5b5020a034b6c7f4` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:377`

```dart
(ctx)
```

Sestaví posuvný obsah potvrzení, platnost změny a dvojici akcí.

**Vstupy, výsledek, účinky a meze:** Použije předem spočítané rozdíly a příklady. Dialog nese klíč b7_iob_potvrzeni; jeho kontext se používá pro zavření. Serverová validace zde ještě neproběhla.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-5d47563ad9cdcc6f"></a>
### `_IobNastaveniPageState._potvrd.@builder:1.@onPressed:1`

**ID:** `SYMBOL-5d47563ad9cdcc6f` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:402`

```dart
()
```

Zruší potvrzení změny.

**Vstupy, výsledek, účinky a meze:** Vrátí false přes Navigator.pop(ctx,false); volající _uloz skončí bez požadavku a bez změny parametrů.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-984506f0784c40be"></a>
### `_IobNastaveniPageState._potvrd.@builder:1.@onPressed:2`

**ID:** `SYMBOL-984506f0784c40be` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:407`

```dart
()
```

Potvrdí zobrazený návrh v dialogu.

**Vstupy, výsledek, účinky a meze:** Vrátí true přes Navigator.pop(ctx,true). Neodesílá PUT sama; následující _uloz sestavuje payload po tomto asynchronním bodě.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-13753a6611b1f773"></a>
### `_IobNastaveniPageState._uloz`

**ID:** `SYMBOL-13753a6611b1f773` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:416`

```dart
Future<void> _uloz({bool vychozi = false})
```

Po potvrzení odešle vlastní řádek, celou předvolbu nebo příkaz obnovení výchozí sady.

**Vstupy, výsledek, účinky a meze:** Před dialogem zachytí kandidátní tabulku a ověří vybraný řádek, kromě obnovy výchozího nastavení. Po dialogu znovu čte živou volbu/podtyp/ruční čísla; nemá vstupní ochranu proti souběžnému volání. Busy zapne až před PUT. Úspěch přebere a ukáže zprávy varování.422, Dio a obecné chyby ukáže dialogem; po zániku widgetu UI nemění. Kontroluje mounted, nikoli generaci účtu.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-1e0d5ef4c0d480b9"></a>
### `_IobNastaveniPageState._uloz.@setState:1`

**ID:** `SYMBOL-1e0d5ef4c0d480b9` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:448`

```dart
()
```

Označí probíhající síťové uložení.

**Vstupy, výsledek, účinky a meze:** Nastaví _ukladam=true až po potvrzení a sestavení položek. Běžné ovladače se pak deaktivují, ale tento příznak nebrání již otevřenému druhému potvrzení ani přímému opakovanému vstupu do _uloz.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-10ff8649c4af288e"></a>
### `_IobNastaveniPageState._uloz.@setState:2`

**ID:** `SYMBOL-10ff8649c4af288e` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:453`

```dart
()
```

Převezme odpověď úspěšného PUT do formuláře.

**Vstupy, výsledek, účinky a meze:** Uloží n jako _nastaveni a obnoví hodnoty aktuálně vybraného podtypu. Neověřuje původ odpovědi podle generace účtu; i návrat, který služba nepoužila v kalkulátoru, tak může být zobrazen.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-5ea63fe9711739d5"></a>
### `_IobNastaveniPageState._uloz.@map:1`

**ID:** `SYMBOL-5ea63fe9711739d5` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:457`

```dart
(v)
```

Vybere lidské zprávy ze serverových varování k úspěšnému uložení.

**Vstupy, výsledek, účinky a meze:** Každé IobVarovani mapuje na zprava; nadřazená metoda spojí texty novým řádkem za hlášku úspěchu. Prázdný seznam ponechá jen úspěch.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-8dbd9fb3dbd9be08"></a>
### `_IobNastaveniPageState._uloz.@setState:3`

**ID:** `SYMBOL-8dbd9fb3dbd9be08` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:482`

```dart
()
```

Ukončí indikaci ukládání v bloku finally.

**Vstupy, výsledek, účinky a meze:** Nastaví _ukladam=false jen při mounted. Není to počet rozběhnutých operací: dokončení jednoho ze souběžných PUT může formulář odblokovat, zatímco jiný ještě běží.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-fab1df358dfdb0d0"></a>
### `_IobNastaveniPageState._ukazChybu`

**ID:** `SYMBOL-fab1df358dfdb0d0` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:486`

```dart
Future<void> _ukazChybu(String text)
```

Zobrazí důvod neúspěšného uložení v samostatném dialogu.

**Vstupy, výsledek, účinky a meze:** Přijímá hotový lokalizovaný text a čeká zavření. Neprovádí opakování, rollback ani úpravu parametrů. Klíč b7_iob_chyba_ulozeni identifikuje dialog.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="ui-e634fb9b617c8979"></a>
**Otevření dialogu `UI-e634fb9b617c8979`** (`showDialog<void>`, `iob_nastaveni_page.dart:487`, vlastník `_IobNastaveniPageState._ukazChybu`): Chybový dialog po neúspěšném uložení nastavení IOB (`showDialog<void>`). Text je `iobNastaveniOffline` bez odpovědi serveru, jinak `iobNastaveniOdmitnuto` s kódem HTTP nebo textem výjimky; OK dialog zavře.

<a id="symbol-9f5fdc3997f8d770"></a>
### `_IobNastaveniPageState._ukazChybu.@builder:1`

**ID:** `SYMBOL-9f5fdc3997f8d770` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:489`

```dart
(ctx)
```

Sestaví chybový AlertDialog s textem a tlačítkem OK.

**Vstupy, výsledek, účinky a meze:** Kontext builderu je použit pouze k zavření dialogu; zobrazený text se neparsuje a nevrací datový výsledek.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-68b0c831cdaf72e7"></a>
### `_IobNastaveniPageState._ukazChybu.@builder:1.@onPressed:1`

**ID:** `SYMBOL-68b0c831cdaf72e7` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:494`

```dart
()
```

Zavře chybový dialog.

**Vstupy, výsledek, účinky a meze:** Navigator.pop(ctx) bez hodnoty; neukládá, neobnovuje data a nemění případný návrh v posuvnících.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-1ebbed03526736c0"></a>
### `_IobNastaveniPageState.build`

**ID:** `SYMBOL-1ebbed03526736c0` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:502`

```dart
Widget build(BuildContext context)
```

Obalí obsah stránky záhlavím a bezpečnou plochou displeje.

**Vstupy, výsledek, účinky a meze:** Vyžaduje AppLocalizations, sestaví Scaffold s DT barvami a titulkem. Stavovou větev obsahu deleguje _telo; během renderu síťový požadavek nespouští.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-fd506e383a2d240a"></a>
### `_IobNastaveniPageState._telo`

**ID:** `SYMBOL-fd506e383a2d240a` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:516`

```dart
Widget _telo(AppLocalizations l10n)
```

Sestaví načítání, chybu serveru nebo úplný formulář s předvolbami, posuvníky, analytikou a potvrzením.

**Vstupy, výsledek, účinky a meze:** Načítání má prioritu před chybou. Chyba nabízí opakování a případně upozornění na nenahrané parametry. Úspěšná větev čte uložený i kandidátní řádek; slidery povolí jen Vlastní a neukládající stav. Jejich poloha je oříznutá, textové hodnoty nikoli. Uložit vyžaduje změnu+platnost+nebusy; Obnovit výchozí pouze nebusy. Analytická karta nemá vlastní spinner a ukáže se až po výsledku či chybě.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-dbab43494d143ffc"></a>
### `_IobNastaveniPageState._telo.@onPressed:1`

**ID:** `SYMBOL-dbab43494d143ffc` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:542`

```dart
()
```

Zkusí znovu načíst serverové parametry po chybě.

**Vstupy, výsledek, účinky a meze:** Spustí nečekané _nacti() bez prvni=true, takže znovu nezjišťuje podtyp pera. Neopakuje _nactiNabeh; analytika má samostatné prvotní načtení.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-ae13e56f9de9b362"></a>
### `_IobNastaveniPageState._telo.@callback:1`

**ID:** `SYMBOL-ae13e56f9de9b362` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:585`

```dart
(s)
```

Převezme neprázdný výběr podtypu z dropdownu.

**Vstupy, výsledek, účinky a meze:** Při null nic nedělá, jinak volá _zmenSubtyp. Callback je v běžném UI dostupný jen mimo ukládání; neuložený návrh předchozího typu se neuchovává.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-64cf1a5200d8cdfc"></a>
### `_IobNastaveniPageState._telo.@callback:2`

**ID:** `SYMBOL-64cf1a5200d8cdfc` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:692`

```dart
()
```

Zahájí běžné potvrzení a uložení aktuálního návrhu.

**Vstupy, výsledek, účinky a meze:** Nečekaně volá _uloz(); rodičovská podmínka tlačítka ověřuje změnu/validaci/nebusy. Samotná callback větev neobsahuje další zámek proti opakování.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-e7f4ec0ab397220e"></a>
### `_IobNastaveniPageState._telo.@callback:3`

**ID:** `SYMBOL-e7f4ec0ab397220e` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:714`

```dart
()
```

Zahájí obnovení výchozí předvolby přes potvrzení.

**Vstupy, výsledek, účinky a meze:** Nečekaně volá _uloz(vychozi:true). Odesílá šest podtypů bez čísel s predvolba=vychozi; nejde o návrat k poslední libovolné vlastní sadě.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-5fe368c0c95860ef"></a>
### `RadioGroupIob`

**ID:** `SYMBOL-5fe368c0c95860ef` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:722`

```dart
class RadioGroupIob
```

Zobrazí trojici voleb pomocí dlaždic s ikonou označení.

**Vstupy, výsledek, účinky a meze:** Vlastní pouze prezentační vstupy: vybranou enum hodnotu, povolení, popisky a callback. Neuchovává nový výběr uvnitř sebe; rodič musí reagovat aktualizací stavu.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-17cbf7655a25b9da"></a>
### `RadioGroupIob.new`

**ID:** `SYMBOL-17cbf7655a25b9da` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:726`

```dart
const RadioGroupIob({
    super.key,
    required this.volba,
    required this.povoleno,
    required this.popisy,
    required this.onZmena,
  })
```

Vyžádá úplné podklady pro skupinu voleb.

**Vstupy, výsledek, účinky a meze:** Povinné volba, povoleno, popisy a onZmena; volitelný key. Přítomnost popisku pro každý enum prvek se při konstrukci nevaliduje.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-746a313c4e02f937"></a>
### `RadioGroupIob.build`

**ID:** `SYMBOL-746a313c4e02f937` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:739`

```dart
Widget build(BuildContext context)
```

Pro každou hodnotu IobVolba sestaví dlaždici, označení a dostupnost klepnutí.

**Vstupy, výsledek, účinky a meze:** Aktivní hodnota má zaškrtnutou rádiovou ikonu s DT.accent. Popisek bere nenulovým přístupem z mapy; neúplná mapa může selhat. Povolení vypíná callback, neodstraňuje možnost ze zobrazení.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

<a id="symbol-b787ecd5871097ff"></a>
### `RadioGroupIob.build.@callback:1`

**ID:** `SYMBOL-b787ecd5871097ff` · **Umístění:** `mobile/lib/presentation/pages/settings/iob_nastaveni_page.dart:756`

```dart
()
```

Předá rodiči konkrétní vybranou předvolbu.

**Vstupy, výsledek, účinky a meze:** Volá onZmena(v) pouze u povolené skupiny. Žádná síť ani vlastní setState; změnu kandidáta zajišťuje stav stránky.

**Souvislosti:** [Načtení, editace, potvrzení a souběh](../../technika/iob-nastaveni-obrazovka.md), [služba a výpočet](../../technika/iob-mobil.md).

