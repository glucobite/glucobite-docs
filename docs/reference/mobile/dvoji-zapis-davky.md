# Reference kontroly možného dvojího zápisu dávky

[Reference](../README.md) · [Technický průchod](../../technika/dvoji-zapis-davky.md) · [Uživatelský postup](../../uzivatel/dvoji-zapis-davky.md) · [Pravidlo](../../medicina/dvoji-zapis-davky.md)

Vlastník: mobil / dávky. Přezkum 20. října: všech 17 definic nového párovacího modulu a 13 vymezených definic dotazu po skenu. Celý pen_scan_helper tím není převzatý. Sada 52 kontrol vykonala službu a vybrané obsluhy; Flutter dialogy a síťové vedlejší účinky jsou zkontrolované čtením.

## Modul `mobile/lib/core/services/dvoji_zapis_davky.dart`

<a id="symbol-2c5f35f912969c90"></a>
### `jeRucniDavka`

**ID:** `SYMBOL-2c5f35f912969c90` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:26`

```dart
bool jeRucniDavka(InsulinDoseRow r)
```

Určí, zda řádek představuje ruční dávku bez přiřazeného sériového čísla.

**Vstupy, výsledek, účinky a meze:** Musí mít source přesně 'manual' a penSerial null nebo prázdný. Sama nefiltruje isDeleted/isPrime ani platnost množství. Používají oba párovací průchody; samotný prázdný identifikátor pera u jiného zdroje nestačí.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-bbea76b8d93e1256"></a>
### `jeDavkaZPera`

**ID:** `SYMBOL-bbea76b8d93e1256` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:30`

```dart
bool jeDavkaZPera(InsulinDoseRow r)
```

Zařadí řádek mezi dávky s neprázdným sériovým číslem pera.

**Vstupy, výsledek, účinky a meze:** Kontroluje pouze penSerial; nepožaduje source='novopen6', konkrétní model ani ověření NFC původu. Historie před voláním odstraní smazané záznamy a prostřiky. Řádek se zdrojem manual a neprázdným penSerial projde jako pero.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-7125076453bd455d"></a>
### `moznaTatazDavka`

**ID:** `SYMBOL-7125076453bd455d` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:34`

```dart
bool moznaTatazDavka({
  required double rucniU,
  required String? rucniTyp,
  required DateTime rucniCas,
  required double peroU,
  required String? peroTyp,
  required DateTime peroCas,
})
```

Porovná množství, čas a známý typ dvou záznamů pro nabídnutí kontroly.

**Vstupy, výsledek, účinky a meze:** Vstupy jsou rucniU/peroU v U, dva DateTime a nullable texty typu. Nejprve odmítne absolutní rozdíl >0,5+1e−9 U; potom absolutní časový rozdíl >30 minut; nakonec dva neprázdné trimované typy, které nejsou shodné včetně velikosti písmen. Chybějící typ neblokuje. Přesné časové meze jsou včetně. Nekontroluje kladnost, konečnost, skutečné podání, podtyp inzulinu ani ID účtu; výstup bool je kandidatura k dotazu, ne potvrzení totožnosti.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-ef46152e2d8d3dab"></a>
### `klicDvojiceDavek`

**ID:** `SYMBOL-ef46152e2d8d3dab` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:52`

```dart
String klicDvojiceDavek({
  required String rucniLocalUuid,
  required String peroKlic,
})
```

Spojí identitu ručního záznamu a idempotentní klíč importované dávky.

**Vstupy, výsledek, účinky a meze:** Vrací rucniLocalUuid + '|' + peroKlic bez hashování či escapování. Neobsahuje aktuální čas, množství ani userId. Slouží pouze místnímu zapamatování odpovědi; předaný klíč musí odpovídat skutečně uloženému importu, včetně případné přípony rozlišení.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-d8b6b0f54a655c7e"></a>
### `DvojiZapisKandidat`

**ID:** `SYMBOL-d8b6b0f54a655c7e` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:59`

```dart
class DvojiZapisKandidat
```

Nese jeden navržený pár ručního databázového řádku a nově importované dávky.

**Vstupy, výsledek, účinky a meze:** Neměnné reference rucni a pero, getter klic. Objekt sám neprovádí kontrolu podobnosti ani mazání. Vytváří jej najdiDvojiZapisy; dialog čte jeho časy a množství, obsluha rozhodnutí pracuje s ručním localId.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-4f2489d3ca0330e7"></a>
### `DvojiZapisKandidat.new`

**ID:** `SYMBOL-4f2489d3ca0330e7` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:61`

```dart
const DvojiZapisKandidat({required this.rucni, required this.pero})
```

Uloží oba povinné členy kandidáta.

**Vstupy, výsledek, účinky a meze:** Const konstruktor vyžaduje InsulinDoseRow rucni a InsulinDose pero. Neprovádí validaci ani nové načtení z databáze; platnost snímku zajišťuje volající.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-c4c98b73dc1e8f58"></a>
### `DvojiZapisKandidat.klic`

**ID:** `SYMBOL-c4c98b73dc1e8f58` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:66`

```dart
String get klic
```

Odvodí klíč této konkrétní dvojice.

**Vstupy, výsledek, účinky a meze:** Deleguje klicDvojiceDavek s rucni.localUuid a pero.idempotencyKey. Nemá samostatnou cache ani zápis; následná změna množství/času při zachovaných identitách klíč nemění.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-af4cee0871ed4a6c"></a>
### `DvojiZapisVolby`

**ID:** `SYMBOL-af4cee0871ed4a6c` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:72`

```dart
class DvojiZapisVolby
```

Vlastní místní seznam odpovědí, že dva záznamy patří dvěma dávkám.

**Vstupy, výsledek, účinky a meze:** Statická služba používá SharedPreferences a klíč u14_dvoji_zapis_dve_davky_v1. Seznam je omezen na posledních 300 zápisů. Čtení vrací množinu; zápis zachová pořadí ostatních položek a zvolenou přesune na konec. Nejde o synchronizovaný serverový stav; AccountSwitchCleanup jej řadí mezi osobní údaje.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-f560db0733ccc524"></a>
### `DvojiZapisVolby._`

**ID:** `SYMBOL-f560db0733ccc524` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:75`

```dart
DvojiZapisVolby._()
```

Zabrání běžnému vytváření instancí statického úložiště voleb.

**Vstupy, výsledek, účinky a meze:** Soukromý bezparametrický konstruktor nemá tělo s účinky; produkční volání používají statické metody a konstanty. Nevykonán jako samostatná větev.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-aa59877bb9d85e6e"></a>
### `DvojiZapisVolby.dveDavky`

**ID:** `SYMBOL-aa59877bb9d85e6e` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:82`

```dart
static Set<String> dveDavky(SharedPreferences prefs)
```

Načte množinu dříve potvrzených odlišných dvojic.

**Vstupy, výsledek, účinky a meze:** getStringList převede na Set, null i jakoukoli zachycenou chybu na prázdnou množinu. Duplicitní položky se při čtení ztratí. Nenastavuje limit na již načtený seznam a neloguje chybu; důsledkem chyby může být znovu nabídnuté upozornění.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-2f95f03d22e8e557"></a>
### `DvojiZapisVolby.ulozDveDavky`

**ID:** `SYMBOL-2f95f03d22e8e557` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:90`

```dart
static Future<void> ulozDveDavky(
    SharedPreferences prefs,
    String klic,
  )
```

Přidá nebo obnoví jednu odpověď na konci omezeného seznamu.

**Vstupy, výsledek, účinky a meze:** Z přečteného seznamu odstraní všechny výskyty stejného klic, přidá jej na konec, při délce >300 ponechá posledních 300 položek a await setStringList. Ostatní duplicitní klíče nesjednocuje. Výjimky čtení/zápisu propouští, bool false zápisu ignoruje. Nemá transakci, mutex ani kontrolu generace účtu. Současná UI obsluha může skončit bez upozornění, i když false znamenal neuložení.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-14dcbd78f20bf8c6"></a>
### `DvojiZapisVolby.ulozDveDavky.@where:1`

**ID:** `SYMBOL-14dcbd78f20bf8c6` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:96`

```dart
(k)
```

Vynechá předchozí výskyty právě zapisovaného klíče.

**Vstupy, výsledek, účinky a meze:** Ponechá k != klic. Ostatní pořadí i duplicity zachová; nejde o celkovou deduplikaci seznamu. Stabilní událost: příprava přesunu zvolené dvojice na konec seznamu.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-acf3a8c731582eb7"></a>
### `najdiDvojiZapisy`

**ID:** `SYMBOL-acf3a8c731582eb7` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:106`

```dart
Future<List<DvojiZapisKandidat>> najdiDvojiZapisy({
  required InsulinDoseDao dao,
  required List<InsulinDose> noveZPera,
  Set<String> vyloucitKlice = const <String>{},
  Set<String> dveDavky = const <String>{},
})
```

Ke každé nové dávce z pera vybere nejbližší dosud nepoužitou podobnou ruční dávku.

**Vstupy, výsledek, účinky a meze:** Asynchronně prochází noveZPera v dodaném pořadí. Vyloučené klíče přeskočí ještě před dotazem. DAO požádá o ±30 minut, filtruje nesmazané neprostřikové ruční řádky, nepoužité localId, nezapamatované dvojice a moznaTatazDavka. Seřadí podle absolutní vzdálenosti času, vezme první a označí ruční ID jako použité. Nehledá globálně optimální párování; rovnost vzdáleností nemá druhý rozlišovací klíč. Vrátí seznam kandidátů, nic nemaže. Chyba DAO se propouští do vnější obsluhy.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-a522bb2c5d0b9aa3"></a>
### `najdiDvojiZapisy.@where:1`

**ID:** `SYMBOL-a522bb2c5d0b9aa3` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:125`

```dart
(r)
```

Vyřadí ruční kandidáty, které se nemají nabídnout této nové dávce.

**Vstupy, výsledek, účinky a meze:** Krátce vyhodnocuje !isDeleted, !isPrime, jeRucniDavka, dosud nepoužité localId, nepřítomnost konkrétního klíče v dveDavky a podobnost času/množství/typu. Záporná volba platí pro dvojici, nikoli pro všechny budoucí záznamy tohoto pera.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-cf6f38ff8bdd8064"></a>
### `najdiDvojiZapisy.@sort:1`

**ID:** `SYMBOL-cf6f38ff8bdd8064` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:147`

```dart
(a, b)
```

Seřadí vhodné ruční záznamy podle vzdálenosti od právě zpracované dávky.

**Vstupy, výsledek, účinky a meze:** Porovnává absolutní Duration a.timestamp−p.timestamp a obdobně b. Neupřednostňuje menší rozdíl množství ani starší/novější čas jako druhé kritérium. U shody nevyvozuje dokumentace stabilní výběr z nestabilního sort.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-8dbae2fb468d237a"></a>
### `nevyreseneDvojiZapisy`

**ID:** `SYMBOL-8dbae2fb468d237a` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:159`

```dart
Map<int, int> nevyreseneDvojiZapisy(
  Iterable<InsulinDoseRow> davky, {
  Set<String> dveDavky = const <String>{},
})
```

Připraví obousměrnou mapu párů pro zvýraznění historie.

**Vstupy, výsledek, účinky a meze:** Ze vstupních řádků odstraní smazané/prostřiky, rozdělí ruční a pera, prochází pera v pořadí vstupu a každému najde nejbližší nepoužitou podobnou ruční dávku. Přesná shoda vzdáleností ponechá první již vybranou ruční položku. Zapamatované dvojice přeskočí. Výstup mapuje obě localId na protějšek; neobsahuje vysvětlení ani změnu DB. Deník poskytuje všechny načtené dávky svého rozsahu před textovým hledáním, nikoli neomezenou celou historii.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-c5fbf4cede8a8f89"></a>
### `nevyreseneDvojiZapisy.@where:1`

**ID:** `SYMBOL-c5fbf4cede8a8f89` · **Umístění:** `mobile/lib/core/services/dvoji_zapis_davky.dart:167`

```dart
(d)
```

Omezí historii na nesmazané dávky, které nejsou prostřikem.

**Vstupy, výsledek, účinky a meze:** Pouze !isDeleted && !isPrime, bez filtru syncStatus. Navazující klasifikace určí ruční/pero a další porovnání podobnost; tento callback sám nepotvrzuje duplicitu.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

## Modul `mobile/lib/presentation/utils/pen_scan_helper.dart`

<a id="symbol-8251685439a29677"></a>
### `DvojiZapisOdpoved`

**ID:** `SYMBOL-8251685439a29677` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1366`

```dart
enum DvojiZapisOdpoved
```

Rozliší dvě výslovné odpovědi dialogu.

**Vstupy, výsledek, účinky a meze:** tataz znamená přejít k potvrzení smazání ručního záznamu; dveDavky znamená uložit výjimku pro dvojici. Zavření dialogu reprezentuje null mimo enum. Žádná hodnota sama nevytváří dávku.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-34c76ef45108f149"></a>
### `_hhmmDvoji`

**ID:** `SYMBOL-34c76ef45108f149` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1369`

```dart
String _hhmmDvoji(DateTime t)
```

Zobrazí čas záznamu v místním čase telefonu jako HH:MM.

**Vstupy, výsledek, účinky a meze:** Volá DateTime.toLocal a doplní hodinu/minutu nulou. Vynechá datum a sekundy; neprovádí korekci hodin pera. Slouží oběma časům v porovnávacím dialogu.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-81acd63962fd7977"></a>
### `_jednotkyDvoji`

**ID:** `SYMBOL-81acd63962fd7977` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1375`

```dart
String _jednotkyDvoji(double u)
```

Zformátuje počet U pro porovnání obou záznamů.

**Vstupy, výsledek, účinky a meze:** Celočíselná hodnota má nula desetinných míst, ostatní jedno a desetinnou čárku. Formát neovlivňuje nezaokrouhlené porovnání moznaTatazDavka; vstup nemá vlastní validaci konečnosti.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-d8e8dee72e2233f6"></a>
### `ukazDotazDvojiZapis`

**ID:** `SYMBOL-d8e8dee72e2233f6` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1379`

```dart
Future<DvojiZapisOdpoved?> ukazDotazDvojiZapis(
  BuildContext context,
  DvojiZapisKandidat k,
)
```

Otevře dialog s porovnáním ruční a importované dávky.

**Vstupy, výsledek, účinky a meze:** Z kontextu vyžaduje AppLocalizations a vrací Future nullable enumu z showDialog. Ukáže lokální časy, množství a vysvětlení dalšího potvrzení. Zpět či zavření mimo dialog vrací null. Samotné sestavení Flutter widgetu nebylo v dokumentační sadě spuštěno.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="ui-37d35b21b2dcbe29"></a>
**Otevření dialogu `UI-37d35b21b2dcbe29`** (`showDialog<DvojiZapisOdpoved>`, `pen_scan_helper.dart:1378`, vlastník `ukazDotazDvojiZapis`): Dotaz na dvojí zápis jedné dávky (`showDialog<DvojiZapisOdpoved>`): ruční dávka a dávka z pera s časy a jednotkami a krátké vysvětlení. `u14DvojiZapisNe` vrátí `dveDavky`, `u14DvojiZapisAno` vrátí `tataz`; zavření mimo dialog nebo zpět vrátí `null`.

<a id="symbol-665483d4d7dc3f00"></a>
### `ukazDotazDvojiZapis.@builder:1`

**ID:** `SYMBOL-665483d4d7dc3f00` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1388`

```dart
(ctx)
```

Vykreslí obsah dialogu a obě rozlišitelné odpovědi.

**Vstupy, výsledek, účinky a meze:** AlertDialog s klíčem u14_dvoji_zapis_dialog, nadpisem, otázkou, detailem a vysvětlením. První textové tlačítko Ne a druhé vyplněné Ano; builder nemění DB. Události mají vlastní stabilní identifikátory.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-f5c8ce84eff56a3b"></a>
### `ukazDotazDvojiZapis.@builder:1.@onPressed:1`

**ID:** `SYMBOL-f5c8ce84eff56a3b` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1418`

```dart
()
```

Vrátí odpověď, že jde o dvě dávky.

**Vstupy, výsledek, účinky a meze:** UI-DOUBLE-DOSE-KEEP-BOTH: Navigator.pop(ctx, dveDavky). Uložení výjimky probíhá až v navazující obsluze; tento callback nemá vlastní zápis ani potvrzení perzistence.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-95449234d3a07bcd"></a>
### `ukazDotazDvojiZapis.@builder:1.@onPressed:2`

**ID:** `SYMBOL-95449234d3a07bcd` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1423`

```dart
()
```

Vrátí odpověď, že má následovat kontrola odstranění ruční duplicity.

**Vstupy, výsledek, účinky a meze:** UI-DOUBLE-DOSE-SAME: Navigator.pop(ctx, tataz). Dávku ještě nemaže; následně se otevře druhý dialog potvrditSmazaniDavky.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-ed2aa350b166e1e9"></a>
### `akceTatazDavka`

**ID:** `SYMBOL-ed2aa350b166e1e9` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1431`

```dart
Future<bool> akceTatazDavka({
  required InsulinDoseDao dao,
  required InsulinDoseRow rucni,
  required Future<bool> Function() potvrditSmazani,
})
```

Po dalším výslovném potvrzení zavolá existující smazání ruční dávky.

**Vstupy, výsledek, účinky a meze:** Přijímá DAO, snímek ručního řádku a asynchronní potvrditSmazani. False ihned vrací false. True čeká na smazatDavkuZHistorie a vrací true. Výjimku propouští, výsledek počtu změněných DB řádků neověřuje. Před smazáním znovu nenačítá kandidáta, nekontroluje generaci účtu ani znovu neporovnává podobnost. Žádné přímé smazání dávky z pera.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-ed45a7f98e538fee"></a>
### `provedOdpovedDvojiZapisu`

**ID:** `SYMBOL-ed45a7f98e538fee` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1446`

```dart
Future<bool> provedOdpovedDvojiZapisu({
  required InsulinDoseDao dao,
  required SharedPreferences prefs,
  required DvojiZapisKandidat kandidat,
  required DvojiZapisOdpoved? odpoved,
  required Future<bool> Function() potvrditSmazani,
})
```

Převede zvolenou odpověď na smazání nebo uložení výjimky.

**Vstupy, výsledek, účinky a meze:** tataz deleguje na akceTatazDavka; dveDavky čeká na ulozDveDavky a vrací false; null vrací false bez účinků. True zde znamená dokončenou lokální cestu smazání, false nerozlišuje zrušení, dvě dávky a neuložený bool výsledek preferencí. Síťový sync provádí až volající.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-fcf905b3459549af"></a>
### `zeptatSeNaDvojiZapisyPoSkenu`

**ID:** `SYMBOL-fcf905b3459549af` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1476`

```dart
Future<void> zeptatSeNaDvojiZapisyPoSkenu({
  required BuildContext context,
  required InsulinDoseDao dao,
  required List<InsulinDose> noveZPera,
  Set<String> vyloucitKlice = const <String>{},
  ScaffoldMessengerState? messenger,
})
```

Po dokončeném importu postupně nabídne nové kandidáty a zpracuje jejich odpovědi.

**Vstupy, výsledek, účinky a meze:** Prázdné noveZPera ihned ukončí. Lokalizaci získává před try, potom získá prefs, všechny kandidáty a pro každého ověřuje context.mounted před/po prvním dialogu. Vnitřní obsluha po smazání nabídne snackbar a při registrovaném SyncService spustí unawaited sync s logem chyby. Catch vnitřní volby používá text o selhání smazání také pro chybu zápisu odpovědi Ne. Vnější catch pouze loguje. Komentář nikdy nehází neplatí bezpodmínečně pro získání lokalizace před try. Bez own account generation nebo nové DB validace mezi dialogy. Prohlédnuto staticky, ne spuštěno ve Flutteru.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-f005e95049270b70"></a>
### `zeptatSeNaDvojiZapisyPoSkenu.@potvrditSmazani:1`

**ID:** `SYMBOL-f005e95049270b70` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1507`

```dart
()
```

Otevře druhý, existující dialog smazání v zachyceném kontextu.

**Vstupy, výsledek, účinky a meze:** UI-DOUBLE-DOSE-CONFIRM-DELETE: deleguje potvrditSmazaniDavky(potvrzeniContext), které převede zavření/null na false. Větvení potvrdit/nepotvrdit se testuje náhradním callbackem, skutečný dialog a životnost kontextu nikoli.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-9cb7a142ff8214bb"></a>
### `zeptatSeNaDvojiZapisyPoSkenu.@then:1`

**ID:** `SYMBOL-9cb7a142ff8214bb` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1517`

```dart
(_)
```

Ukončí úspěšný asynchronní sync po smazání bez dalšího zobrazení.

**Vstupy, výsledek, účinky a meze:** Prázdný callback ignoruje vrácený výsledek. Samotný úspěch Future se nepromítá do nového dokladu o přijetí smazání serverem.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

<a id="symbol-5972efd1bab928cc"></a>
### `zeptatSeNaDvojiZapisyPoSkenu.@onError:1`

**ID:** `SYMBOL-5972efd1bab928cc` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1518`

```dart
(Object e)
```

Zaloguje selhání dodatečného syncu po lokálním smazání.

**Vstupy, výsledek, účinky a meze:** Píše [PenScan] sync a chybu; neobnovuje ruční řádek, nevrací již zobrazenou hlášku a nevytváří nový dávkový záznam. Neúspěšné odeslání dál řeší existující synchronizační stav.

**Souvislosti:** [Výběr a životní cyklus dvojice](../../technika/dvoji-zapis-davky.md), [matematické meze](../../medicina/dvoji-zapis-davky.md), [rozhodnutí uživatele](../../uzivatel/dvoji-zapis-davky.md).

