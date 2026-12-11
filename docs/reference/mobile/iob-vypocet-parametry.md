# Mobilní IOB: výpočet a tabulky parametrů

[Reference](../README.md) · [Mobilní tok IOB](../../technika/iob-mobil.md) · [Matematika](../../medicina/iob.md)

Všech 29 symbolů dvou celých modulů. Původní implementace vykonána izolovaně; typ dávky a Flutter notifier nahrazeny výslovnými nosiči.

## Modul `mobile/lib/utils/iob_parametry.dart`

<a id="symbol-bcf2c2840987c95f"></a>
### `IobMeze`

**ID:** `SYMBOL-bcf2c2840987c95f` · **Umístění:** `mobile/lib/utils/iob_parametry.dart:31`

```dart
class IobMeze
```

Sdružuje číselná omezení editoru aktivního inzulinu, aby posuvníky a validátor používaly stejná pravidla.

**Vstupy, výsledek, účinky a meze:** DIA 240–540 minut po 15, upozornění pod 300; vrchol po 5 minutách, Fiasp/Lyumjev 35–100 a ostatní 50–120. Rezerva vůči polovině DIA je 5 minut. Jde o konstanty projektu, nikoli individuální léčebné doporučení. Nemá instanci ani vedlejší účinky; čte ji IobNastaveniPage a validujIobParametr.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-46f2a74764672db4"></a>
### `IobMeze.peak`

**ID:** `SYMBOL-46f2a74764672db4` · **Umístění:** `mobile/lib/utils/iob_parametry.dart:51`

```dart
static (int, int) peak(String subtyp)
```

Vrátí dolní a horní mez vrcholu pro zadaný podtyp.

**Vstupy, výsledek, účinky a meze:** String subtyp → dvojice int v minutách. Přesná shoda fiasp/lyumjev znamená (35,100), každý jiný řetězec (50,120). Samotný helper nepotvrzuje, že je podtyp známý, a nenormalizuje velikost písmen.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-442b5cbee4d39fac"></a>
### `IobMeze.peakMaxProDia`

**ID:** `SYMBOL-442b5cbee4d39fac` · **Umístění:** `mobile/lib/utils/iob_parametry.dart:56`

```dart
static int peakMaxProDia(int diaMin)
```

Určí horní mez vrcholu danou matematickou rezervou od poloviny doby působení.

**Vstupy, výsledek, účinky a meze:** Int DIA v minutách → DIA~/2−5. Celočíselné dělení odřízne zbytek; pro 241 vyjde 115. Neomezuje vstup na 240–540 ani nezaokrouhluje výsledek na krok posuvníku. UI mez následně kombinuje s mezí daného podtypu.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-8bd5fdbd2b14cd2f"></a>
### `IobPredvolby`

**ID:** `SYMBOL-8bd5fdbd2b14cd2f` · **Umístění:** `mobile/lib/utils/iob_parametry.dart:61`

```dart
class IobPredvolby
```

Uchovává tři úplné konstantní sady pro šest podtypů rychlého inzulinu.

**Vstupy, výsledek, účinky a meze:** Loop používá DIA 360, předvolba 5 h (podle jiného open-source systému pro řízení pumpy) DIA 300; odlišné vrcholy i migrační hodnoty jsou v tabulce technické kapitoly. Migrace zachovává předchozí hodnoty a používá se také v nenahraném mobilním fallbacku. Volba tabulky sama nic nezapisuje; předvolby posílá editor a server je znovu ověřuje.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-eb4ebc42de94fdfc"></a>
### `IobValidace`

**ID:** `SYMBOL-eb4ebc42de94fdfc` · **Umístění:** `mobile/lib/utils/iob_parametry.dart:97`

```dart
class IobValidace
```

Představuje výsledek kontroly jedné dvojice DIA/vrchol: zvlášť odmítající chyby a nezablokující varování.

**Vstupy, výsledek, účinky a meze:** Obsahuje List\<String> chyby a varovani. Sama data nekopíruje ani neověřuje význam kódů; platnost odvozuje jen z prázdnosti chyb. Žádné síťové či úložné účinky.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-bdb5829b71b01fbf"></a>
### `IobValidace.new`

**ID:** `SYMBOL-bdb5829b71b01fbf` · **Umístění:** `mobile/lib/utils/iob_parametry.dart:99`

```dart
const IobValidace(this.chyby, this.varovani)
```

Uloží předané seznamy chyb a varování do výsledku validace.

**Vstupy, výsledek, účinky a meze:** Const konstruktor přijímá dva seznamy; neprovádí kontrolu ani hlubokou neměnnost předaných listů. Obvykle jej vytváří validujIobParametr.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-70360d725a8077e7"></a>
### `IobValidace.platne`

**ID:** `SYMBOL-70360d725a8077e7` · **Umístění:** `mobile/lib/utils/iob_parametry.dart:108`

```dart
bool get platne
```

Řekne, zda kontrola dovoluje pokračovat k potvrzení nastavení.

**Vstupy, výsledek, účinky a meze:** Vrací chyby.isEmpty. Přítomnost varování platnost neblokuje; neslouží jako potvrzení úspěšného serverového uložení.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-bf0bf278d88ac584"></a>
### `validujIobParametr`

**ID:** `SYMBOL-bf0bf278d88ac584` · **Umístění:** `mobile/lib/utils/iob_parametry.dart:111`

```dart
IobValidace validujIobParametr({
  required String subtyp,
  required int diaMin,
  required int peakMin,
})
```

Zkontroluje podtyp, rozsahy, kroky a odstup vrcholu od poloviny DIA před uložením.

**Vstupy, výsledek, účinky a meze:** Povinné subtyp:String, diaMin:int a peakMin:int. Neznámý přesný podtyp vrátí jen neznamy_subtyp. Jinak sbírá dia_mimo_meze, dia_krok, peak_mimo_meze, peak_krok a peak_nad_polovinou_dia v tomto pořadí. Poslední podmínka je peak*2>DIA−10. Jen bez chyb přidá dia_pod_5h při DIA<300. Vrací IobValidace, bez změny vstupů, sítě nebo zápisu. Číselnou shodu s backendem kontroluje sdílený fixture.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-3d8985825de9e97d"></a>
### `iobTabulkaPouzitelna`

**ID:** `SYMBOL-3d8985825de9e97d` · **Umístění:** `mobile/lib/utils/iob_parametry.dart:139`

```dart
bool iobTabulkaPouzitelna(IobTabulka? p)
```

Rozliší úplnou tabulku, kterou lze matematicky vložit do modelu IOB, od neúplné či nepřípustné tabulky.

**Vstupy, výsledek, účinky a meze:** Nullable mapa podtyp → {dia,peak}. Vyžaduje všech šest podtypů, obě celá čísla, DIA>0, peak>0 a 2*peak<DIA. Extra položky ignoruje. Záměrně nekontroluje UI rozsahy ani kroky: například DIA 1000 a peak 1 může být matematicky použitelné. Bez vedlejšího účinku.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-0ed65297e2c0db2e"></a>
### `iobTabulkaZJson`

**ID:** `SYMBOL-0ed65297e2c0db2e` · **Umístění:** `mobile/lib/utils/iob_parametry.dart:156`

```dart
IobTabulka? iobTabulkaZJson(Object? raw)
```

Převede serverový nebo cache JSON na úplnou matematicky použitelnou tabulku.

**Vstupy, výsledek, účinky a meze:** Neobjekt, chybějící řádek, nečíselná či zlomková hodnota nebo nepoužitelná tabulka vrátí null. Preferuje dia_min/peak_min před dia/peak přes operátor ??; přijímá celočíselné double. NaN se odmítne; Infinity může při toInt vyhodit UnsupportedError, protože tato funkce nemá catch. Výstup obsahuje jen šest známých podtypů a jejich dia/peak; neověřuje původ hodnot.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-612984dc09c55aad"></a>
### `iobTabulkaDoJson`

**ID:** `SYMBOL-612984dc09c55aad` · **Umístění:** `mobile/lib/utils/iob_parametry.dart:175`

```dart
Map<String, Map<String, int>> iobTabulkaDoJson(IobTabulka p)
```

Zkopíruje tabulku do dvojic dia/peak pro uložení cache.

**Vstupy, výsledek, účinky a meze:** Prochází všechny předané položky včetně extra klíčů a vytváří nové vnitřní mapy. Vynucuje existenci dia/peak pomocí !, takže neúplný řádek může vyhodit typovou chybu. Neověřuje meze, účet ani matematickou platnost; skutečný zápis dělá služba.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-702a1a6d1f96d7da"></a>
### `iobTabulkySeShoduji`

**ID:** `SYMBOL-702a1a6d1f96d7da` · **Umístění:** `mobile/lib/utils/iob_parametry.dart:182`

```dart
bool iobTabulkySeShoduji(IobTabulka a, IobTabulka b)
```

Porovná hodnoty šesti podporovaných podtypů při hledání změny nastavení nebo známé předvolby.

**Vstupy, výsledek, účinky a meze:** Dvě tabulky → bool. Chybějící řádek znamená false, jinak porovnává dia a peak; extra položky ignoruje. Dva existující prázdné řádky mají null==null, takže shoda sama není validace použitelnosti. Neprovádí normalizaci ani zápis.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

## Modul `mobile/lib/utils/iob_calculator.dart`

<a id="symbol-80c8f22be61b8255"></a>
### `IobCalculator`

**ID:** `SYMBOL-80c8f22be61b8255` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:8`

```dart
class IobCalculator
```

Počítá modelový zbytek účinku rychlých dávek pro přehled, kalkulačku, graf jídla a příklad v nastavení.

**Vstupy, výsledek, účinky a meze:** Statický stav je samostatný pro každý isolate: aktivní úplná tabulka, její verze a změnový čítač. Bez načtení používá migrační sadu; deklarace dia=300 je starší kompatibilní konstanta, dnešní okno je dynamické. Nečte databázi ani server. Filtraci smazání a výběr účtu zajišťuje volající DAO; zde se filtrují prostřiky, typ a čas. Přesná rovnice i rozdíly server/mobil jsou ve společné kartě IOB.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-595f4e12d64bf0ea"></a>
### `IobCalculator._`

**ID:** `SYMBOL-595f4e12d64bf0ea` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:46`

```dart
IobCalculator._()
```

Zabraňuje běžnému vytváření instance kalkulátoru.

**Vstupy, výsledek, účinky a meze:** Soukromý prázdný konstruktor; veškeré rozhraní je statické. Neprovádí inicializační síťové ani úložné operace.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-5c062522c0c59596"></a>
### `IobCalculator.zmenaParametru`

**ID:** `SYMBOL-5c062522c0c59596` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:103`

```dart
static ValueListenable<int> get zmenaParametru
```

Zpřístupní posluchačům čítač změn aktivní tabulky.

**Vstupy, výsledek, účinky a meze:** Vrací ValueListenable\<int>. Změna verze nebo hodnot při nastavParametry a reset již načteného stavu zvyšuje čítač. Dashboard podle signálu obnoví odběr dávek s novým oknem; signál není dokončený serverový přepočet.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-1f4c1fcaa314a8c3"></a>
### `IobCalculator.parametryNactene`

**ID:** `SYMBOL-1f4c1fcaa314a8c3` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:106`

```dart
static bool get parametryNactene
```

Označuje, zda mobil používá aktivní tabulku načtenou pro tento isolate.

**Vstupy, výsledek, účinky a meze:** True právě při _aktivni!=null. Nepotvrzuje stáří, úspěšný zápis cache ani shodu s aktuální odpovědí serveru; stejně jej nastaví načtení cache. Dashboard při false přidá viditelnou poznámku o fallbacku.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-95090db84d30ee42"></a>
### `IobCalculator.verzeParametru`

**ID:** `SYMBOL-95090db84d30ee42` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:110`

```dart
static String? get verzeParametru
```

Vrátí identifikátor právě používané sady.

**Vstupy, výsledek, účinky a meze:** String?; null po resetu nebo před prvním načtením. Samotné nastavParametry přijme i prázdný string. Verze se používá pro porovnání změny, ne pro ověření původu či stáří.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-e94f61be96a58edb"></a>
### `IobCalculator.aktivniParametry`

**ID:** `SYMBOL-e94f61be96a58edb` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:113`

```dart
static Map<String, Map<String, int>> get aktivniParametry
```

Poskytne tabulku, s níž výpočet bez explicitního argumentu pracuje.

**Vstupy, výsledek, účinky a meze:** Aktivní hluboce neměnná kopie, nebo konstantní migrační mapa při nenačteném stavu. Nevybírá historii podle času výpočtu. Background isolate má vlastní oddělený stav.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-4b3b8ff5b869dd15"></a>
### `IobCalculator.oknoMin`

**ID:** `SYMBOL-4b3b8ff5b869dd15` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:117`

```dart
static int get oknoMin
```

Určí délku zpětného výběru dávek odpovídající nynější tabulce.

**Vstupy, výsledek, účinky a meze:** Deleguje oknoProParametry(aktivniParametry). Nejméně 300 minut, jinak nejdelší DIA. Používá jej InsulinDoseDao a mobilní grafy; dávka po své vlastní kratší DIA se ve výpočtu stejně vynechá.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-c9fdf59fcc985084"></a>
### `IobCalculator.oknoProParametry`

**ID:** `SYMBOL-c9fdf59fcc985084` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:121`

```dart
static int oknoProParametry(Map<String, Map<String, int>> parametry)
```

Najde nejdelší DIA v předané mapě, s dolní mezí 300 minut.

**Vstupy, výsledek, účinky a meze:** Projde hodnoty všech klíčů včetně neznámých, ignoruje chybějící dia a hodnoty nepřevyšující dosavadní maximum. Nevyžaduje všech šest podtypů ani validaci peak. Výsledek je int v minutách; bez vedlejšího účinku.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-c8a868499581cd75"></a>
### `IobCalculator.nastavParametry`

**ID:** `SYMBOL-c8a868499581cd75` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:131`

```dart
static void nastavParametry(
    Map<String, Map<String, int>> parametry, {
    required String verze,
  })
```

Přepne mobilní výpočet na úplnou sadu ze služby parametrů.

**Vstupy, výsledek, účinky a meze:** Povinná tabulka a verze. Nejdřív matematická validace; při odmítnutí ArgumentError a stav beze změny. Potom hluboce kopíruje právě šest subtypů do neměnných map, extra klíče zahodí. Při stejných hodnotách i verzi nenotifikuje, jinak zvýší čítač. Stav mění synchronně; potvrzení persistence ani původ účtu tato funkce nekontroluje.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-25d224113a7b3b90"></a>
### `IobCalculator.resetNaNenactene`

**ID:** `SYMBOL-25d224113a7b3b90` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:158`

```dart
static void resetNaNenactene()
```

Odstraní aktivní sadu a vrátí výpočet do fallbacku.

**Vstupy, výsledek, účinky a meze:** Vynuluje _aktivni a _verze. Čítač zvýší jen pokud aktivní sada existovala. Nemaže souborovou cache ani nevydává síťový požadavek; používá se při změně generace účtu a úklidu.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-032a2bbaa0ace92f"></a>
### `IobCalculator._isRapid`

**ID:** `SYMBOL-032a2bbaa0ace92f` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:186`

```dart
static bool _isRapid(String? insulinType)
```

Rozhodne, zda typ dávky patří do bolusového IOB.

**Vstupy, výsledek, účinky a meze:** Null se zahrnuje. Jinak lowercase bez trim a přesná množina rapid/novorapid/humalog/apidra/fiasp/lispro/aspart. Bazální, mixed, prázdný string nebo samostatný typ lyumjev se nezahrnou, přestože lyumjev je podporovaný podtyp. Vstupní normalizaci nelze nahrazovat touto klasifikací.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-e42938dbfaffbd58"></a>
### `IobCalculator._paramsForSubtype`

**ID:** `SYMBOL-e42938dbfaffbd58` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:192`

```dart
static Map<String, int> _paramsForSubtype(
    String? subtype,
    Map<String, Map<String, int>> tabulka,
  )
```

Najde parametry vybraného podtypu, případně použije NovoRapid.

**Vstupy, výsledek, účinky a meze:** Nullable subtype a předaná tabulka. Známý klíč po lowercase vrátí odpovídající mapu; bez trim. Neznámý/null vrací tabulka[novorapid]!, takže neúplný explicitní argument může vyhodit. Neověřuje meze ani nekopíruje vrácený řádek.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-1f6674ba71c16277"></a>
### `IobCalculator._detectSubtypeFromName`

**ID:** `SYMBOL-1f6674ba71c16277` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:204`

```dart
static String? _detectSubtypeFromName(String? insulinName)
```

Rozpozná podtyp z názvu inzulinu či pera jako náhradní pravidlo.

**Vstupy, výsledek, účinky a meze:** Null/prázdný název → null. Jinak lowercase substring v pevném pořadí fiasp, novorapid, novomix→novorapid, humalog, lispro→humalog, apidra, glulisine→apidra, lyumjev. První nalezený výraz vyhraje; žádná fuzzy shoda ani čtení uložených per.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-5a8799cd9d5b36f2"></a>
### `IobCalculator.insulinActivityFractionBiexp`

**ID:** `SYMBOL-5a8799cd9d5b36f2` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:214`

```dart
static double insulinActivityFractionBiexp(
    double t,
    double diaMin,
    double peak,
  )
```

Vrátí bezrozměrný zbývající podíl dávky podle exponenciálního modelu.

**Vstupy, výsledek, účinky a meze:** Double stáří t, DIA a peak v minutách. Nejdřív t<=0 → 1, potom t>=DIA → 0, jinak rovnice tau/a/S ze společné matematické karty a omezení konečných čísel na 0–1. Nevaliduje všechny argumenty: například peak=DIA/2 uvnitř intervalu může vrátit NaN, které srovnání neoříznou. Matematický název v kódu se nesmí zaměňovat s klinickou validací.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-019866445ed3b12a"></a>
### `IobCalculator.calculateIob`

**ID:** `SYMBOL-019866445ed3b12a` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:239`

```dart
static double calculateIob(
    List<InsulinDoseRow> doses, {
    DateTime? now,
    Map<String, String>? penSubtypes,
    Map<String, Map<String, int>>? parametry,
  })
```

Připraví celkový IOB v jednotkách pro běžné zobrazení.

**Vstupy, výsledek, účinky a meze:** Seznam InsulinDoseRow a volitelné now, penSubtypes, parametry. Deleguje calculateIobPresne a až výsledný součet formátuje na jedno desetinné místo, potom zpět na double. Nezaokrouhluje jednotlivé příspěvky. Propouští chyby neplatných explicitních vstupů; bez zápisů.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-94c96422148927aa"></a>
### `IobCalculator.calculateIobPresne`

**ID:** `SYMBOL-94c96422148927aa` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:268`

```dart
static double calculateIobPresne(
    List<InsulinDoseRow> doses, {
    DateTime? now,
    Map<String, String>? penSubtypes,
    Map<String, Map<String, int>>? parametry,
  })
```

Sečte nezaokrouhlené příspěvky způsobilých rychlých dávek.

**Vstupy, výsledek, účinky a meze:** Tabulka je explicitní argument nebo aktuální/fallback sada; now je argument nebo DateTime.now. Vynechá isPrime a ne-rapid, spočte stáří inMilliseconds/60000, záporné vynechá. Podtyp: neprázdný u dávky → přesná mapa názvu pera → detekce názvu → legacy Fiasp → NovoRapid. Explicitní neznámý podtyp či prázdná hodnota mapy blokuje detekci názvu. Při stáří>=vlastní DIA vynechá; jinak přičte amount*fraction. Sám nefiltruje smazání, userId, syncStatus ani záporné/NaN množství. Submilisekundové časy se oříznou. Pro historické now stále používá jedinou aktuální tabulku, ne serverovou historii parametrů.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

<a id="symbol-47af1e88d1123222"></a>
### `IobCalculator.prikladIob`

**ID:** `SYMBOL-47af1e88d1123222` · **Umístění:** `mobile/lib/utils/iob_calculator.dart:331`

```dart
static double prikladIob({
    required String subtyp,
    required double davkaU,
    required int minutPo,
    required Map<String, Map<String, int>> parametry,
  })
```

Vytvoří názorný příklad zvolené kandidátní sady pro editor IOB.

**Vstupy, výsledek, účinky a meze:** Povinné subtyp, dávka U, int minutPo a tabulka. Sestaví syntetický InsulinDoseRow s nulovou identitou, časem 2026-01-01 12:00 UTC a typem rapid, pak zavolá calculateIobPresne. Nikam dávku nezapíše. UI používá 4 U po 120/180 minutách; funkce sama hodnoty neomezuje a nejde o skutečný IOB uživatele.

**Souvislosti:** [Výběr dávky, parametrů a historického času](../../technika/iob-mobil.md), [matematická karta](../../medicina/iob.md).

