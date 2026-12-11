# Synchronizace: ukazatel, podrobnosti a potvrzení odmítnutí

[Reference](../README.md) · [Uživatelský postup](../../uzivatel/synchronizace.md) · [Fronta a opakování](../../technika/fronta-a-opakovani.md) · [Potvrzení glykémie](../../technika/glykemie-uloziste-a-odmitnuti.md)

Oba moduly mají úplnou významovou referenci: 10 definic detailů a 51 definic ukazatele. Změna U15 přezkoumána 20. října. Dřívější čisté funkce byly vykonány v dokumentačním ověření se 102 kontrolami; ze současného UI dvě metody a jejich setState callbacky v již započtené sadě 27 kontrol. Widgety, navigace, gesta a všechny streamy Flutteru tím nově spuštěné nejsou.

## Modul `mobile/lib/presentation/widgets/sync_pozornost_podrobnosti.dart`

<a id="symbol-7e4535912568cd16"></a>
### `TypPolozkyPozornosti`

**ID:** `SYMBOL-7e4535912568cd16` · **Umístění:** `mobile/lib/presentation/widgets/sync_pozornost_podrobnosti.dart:7`

```dart
enum TypPolozkyPozornosti
```

Rozliší detail jídla, vazby dávky a jiného záznamu.

**Vstupy, výsledek, účinky a meze:** Pouhý výčtový typ; kategoriím neuděluje různé pokusy ani klinickou závažnost. Používá načtení detailu a textový renderer.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-68196c38b26efc7a"></a>
### `PolozkaPozornosti`

**ID:** `SYMBOL-68196c38b26efc7a` · **Umístění:** `mobile/lib/presentation/widgets/sync_pozornost_podrobnosti.dart:18`

```dart
class PolozkaPozornosti
```

Drží typ, původní důvod, čas položky, volitelný čas cílového jídla a jeho název.

**Vstupy, výsledek, účinky a meze:** Nosič neobsahuje množství inzulinu či hodnotu glykémie. Název a čas jsou stále osobní údaje a patří do vlastního účtu. NacistPolozkyPozornosti doplní místní kontext bez síťového požadavku.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-494df907c8f29418"></a>
### `PolozkaPozornosti.new`

**ID:** `SYMBOL-494df907c8f29418` · **Umístění:** `mobile/lib/presentation/widgets/sync_pozornost_podrobnosti.dart:21`

```dart
const PolozkaPozornosti({
    required this.typ,
    required this.duvod,
    this.cas,
    this.casJidla,
    this.nazev,
  })
```

Vytvoří detail s povinným typem a nullable důvodem; ostatní údaje jsou volitelné.

**Vstupy, výsledek, účinky a meze:** Const konstruktor nevaliduje kombinace ani stáří. Chybějící údaje mají textové fallbacky místo ztráty položky.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-7971fe30d62caade"></a>
### `nacistPolozkyPozornosti`

**ID:** `SYMBOL-7971fe30d62caade` · **Umístění:** `mobile/lib/presentation/widgets/sync_pozornost_podrobnosti.dart:47`

```dart
Future<List<PolozkaPozornosti>> nacistPolozkyPozornosti(
  AppDatabase db,
  Iterable<SyncQueueRow> radky,
)
```

Postupně doplní frontové řádky o jméno/čas jídla nebo čas dávky a cílového jídla; katalogové typy vynechá.

**Vstupy, výsledek, účinky a meze:** Lokální asynchronní čtení. Chybějící entity ponechá s createdAt; výjimku jedné položky nahradí typem jiné s důvodem/časem, pokračuje dál. Nemá vlastní limit pěti. Panel až následně bere prvních pět detailů; celý helper vykonán s paměťovými DAO.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-88b32278d25dae41"></a>
### `casPozornosti`

**ID:** `SYMBOL-88b32278d25dae41` · **Umístění:** `mobile/lib/presentation/widgets/sync_pozornost_podrobnosti.dart:107`

```dart
String casPozornosti(DateTime cas, String localeName)
```

Převede okamžik do místního času a vypíše den/měsíc a HH:mm.

**Vstupy, výsledek, účinky a meze:** Bez roku a sekund. Pro prefix en používá měsíc/den, všechny jiné jazyky den. měsíc. Hodiny/minuty doplní nulami. Textové doklady včetně cs/sk/en formátu; nejde o test systémového časového pásma na telefonu.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-7876dd022dc041ee"></a>
### `lidskyDuvodFronty`

**ID:** `SYMBOL-7876dd022dc041ee` · **Umístění:** `mobile/lib/presentation/widgets/sync_pozornost_podrobnosti.dart:120`

```dart
String lidskyDuvodFronty(String? lastError, AppLocalizations l10n)
```

Převede známé kódy čekání a HTTP/Dio zprávy na lokalizovaný bezpečnější výklad, neznámý text na důvod nevíme.

**Vstupy, výsledek, účinky a meze:** Nepředává celý serverový detail do běžného textu. Permanentní vzor má prioritu. Dio 401/408/429 je výpadek, prostý HTTP 401/408/429 se zde vypíše jako odmítnutí. Výslovně rozlišuje prázdný důvod, čekání a odmítnutí. Neprovádí síť ani opravu fronty.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-8ab87622636f6ac7"></a>
### `coUdelatPozornost`

**ID:** `SYMBOL-8ab87622636f6ac7` · **Umístění:** `mobile/lib/presentation/widgets/sync_pozornost_podrobnosti.dart:159`

```dart
String coUdelatPozornost(PolozkaPozornosti p, AppLocalizations l10n)
```

Z typu a důvodu zvolí další krok: čekání, kontrolu jídla/dávky, nové přiřazení, nahlášení nebo retry.

**Vstupy, výsledek, účinky a meze:** Při odmítnutém jídle u vazby upřednostní čas jídla, jinak čas dávky; chybějící čas je prázdný text. Katalog sem nepatří. Pravidlo vytváří radu pro UI, ne automatickou opravu. Všechny větve textu ověřeny.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-3951ef6895f77663"></a>
### `_jePrechodny`

**ID:** `SYMBOL-3951ef6895f77663` · **Umístění:** `mobile/lib/presentation/widgets/sync_pozornost_podrobnosti.dart:193`

```dart
bool _jePrechodny(String e)
```

Klasifikuje text chyby pro doporučení počkat.

**Vstupy, výsledek, účinky a meze:** U prostého HTTP pouze nepermanentní ≥500; u Dio také neznámý kód/401/408/429. Čisté pravidlo, ne univerzální serverová retry politika. Případná odlišnost textové formy stejného statusu může změnit radu.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-74036732bac1b9f4"></a>
### `textPolozkyPozornosti`

**ID:** `SYMBOL-74036732bac1b9f4` · **Umístění:** `mobile/lib/presentation/widgets/sync_pozornost_podrobnosti.dart:204`

```dart
String textPolozkyPozornosti(PolozkaPozornosti p, AppLocalizations l10n)
```

Sestaví celý popisek typu, času, důvodu a doporučené akce.

**Vstupy, výsledek, účinky a meze:** Čas bez údaje zobrazí ?, název trimuje a při prázdném jej vynechá. Původní neznámou chybu nevypisuje. Čisté složení, bez formátování dávek a bez spuštění doporučeného kroku.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-93e27705cdeb270e"></a>
### `textVysledkuOdeslaniZnovu`

**ID:** `SYMBOL-93e27705cdeb270e` · **Umístění:** `mobile/lib/presentation/widgets/sync_pozornost_podrobnosti.dart:224`

```dart
String textVysledkuOdeslaniZnovu(
  VysledekOdeslaniZnovu v,
  AppLocalizations l10n,
)
```

Mapuje běží/offline/chyba na samostatné zprávy; u hotovo přidá odesláno a případně blokováno/čeká s prvním důvodem.

**Vstupy, výsledek, účinky a meze:** Při nule obou posledních čítačů uvede Nic dalšího nevisí. Nekontroluje jiné typy aktivní fronty; při chybě nevypíše dílčí čítače. Význam souhrnu vyžaduje technické vymezení, samotný text není úplnou kontrolou synchronizace.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

## Modul `mobile/lib/presentation/widgets/pending_sync_indicator.dart`

<a id="symbol-087b8ac6e69f9912"></a>
### `PendingSyncIndicator`

**ID:** `SYMBOL-087b8ac6e69f9912` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:15`

```dart
class PendingSyncIndicator
```

Hlavní indikátor právě běžící synchronizace, omezeného počtu fronty a posledního dokončení.

**Vstupy, výsledek, účinky a meze:** Stateful widget neblokuje práci uživatele. Vedle něj v klidové větvi vzniká samostatná ikona pozornosti.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-a0ba3e2a547de4c6"></a>
### `PendingSyncIndicator.new`

**ID:** `SYMBOL-a0ba3e2a547de4c6` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:22`

```dart
const PendingSyncIndicator({super.key})
```

Vytvoří indikátor s volitelným klíčem.

**Vstupy, výsledek, účinky a meze:** Const konfigurace. Závislosti získává až jeho stav.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-aa7a8cde1ce70b97"></a>
### `PendingSyncIndicator.createState`

**ID:** `SYMBOL-aa7a8cde1ce70b97` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:24`

```dart
State<PendingSyncIndicator> createState()
```

Vytvoří vlastní stav indikátoru.

**Vstupy, výsledek, účinky a meze:** Bez síťového účinku. Životní cyklus řídí Flutter.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-d1d822bea82e349f"></a>
### `_PendingSyncIndicatorState`

**ID:** `SYMBOL-d1d822bea82e349f` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:28`

```dart
class _PendingSyncIndicatorState
```

Udržuje animaci, příznak běhu a poslední čas služby.

**Vstupy, výsledek, účinky a meze:** Vlastní dvě stream subscription a sekundovou animační periodu. Poslední dokončení nemusí být úplný sync všech domén.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-9b6602a81e4b54c5"></a>
### `_PendingSyncIndicatorState.initState`

**ID:** `SYMBOL-9b6602a81e4b54c5` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:38`

```dart
void initState()
```

Načte službu a její aktuální hodnoty, vytvoří animaci a přihlásí oba streamy.

**Vstupy, výsledek, účinky a meze:** Při již běžícím syncu začne rotace okamžitě. Callbacks kontrolují mounted. Registr závislostí musí obsahovat SyncService; chybějící registraci zde nechytá.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-d66cb391ee825ae7"></a>
### `_PendingSyncIndicatorState.initState.@listen:1`

**ID:** `SYMBOL-d66cb391ee825ae7` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:51`

```dart
(syncing)
```

Přebere změnu běhu a spustí nebo zastaví animaci.

**Vstupy, výsledek, účinky a meze:** Po odpojení widgetu nic neudělá. Překreslí spinner versus klidový obsah.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-0508b2699ca2bb83"></a>
### `_PendingSyncIndicatorState.initState.@listen:1.@setState:1`

**ID:** `SYMBOL-0508b2699ca2bb83` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:53`

```dart
()
```

Uloží přijaté syncing do místního příznaku.

**Vstupy, výsledek, účinky a meze:** Změna pouze UI stavu. Samotný sync nespouští.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-78fe7bdf5874cc82"></a>
### `_PendingSyncIndicatorState.initState.@listen:2`

**ID:** `SYMBOL-78fe7bdf5874cc82` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:61`

```dart
(time)
```

Přebere nový čas dokončení, pokud widget stále platí.

**Vstupy, výsledek, účinky a meze:** Žádný časovač pro průběžné stárnutí textu zde není. Text se aktualizuje při následných přestavbách widgetu.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-aea8b5ac4d565168"></a>
### `_PendingSyncIndicatorState.initState.@listen:2.@setState:1`

**ID:** `SYMBOL-aea8b5ac4d565168` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:63`

```dart
()
```

Uloží novou hodnotu času včetně null.

**Vstupy, výsledek, účinky a meze:** Místní UI stav. Null se vykreslí jako nikdy.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-2357bcc8d4ad2ad2"></a>
### `_PendingSyncIndicatorState.dispose`

**ID:** `SYMBOL-2357bcc8d4ad2ad2` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:67`

```dart
void dispose()
```

Odhlásí obě subscription a uvolní animaci.

**Vstupy, výsledek, účinky a meze:** Zastaví vlastní UI zdroje, nezruší běžící sync. Volání super.dispose uzavře životní cyklus.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-fa6c2cb7b7abf310"></a>
### `_PendingSyncIndicatorState.build`

**ID:** `SYMBOL-fa6c2cb7b7abf310` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:75`

```dart
Widget build(BuildContext context)
```

Při běhu zobrazí jen rotující ikonu, jinak pozornost a stream aktivní fronty.

**Vstupy, výsledek, účinky a meze:** Při běhu tato větev pozornost nevykreslí. Databáze se vyžaduje přes registr. V klidu následuje odznak nebo poslední čas; samotný renderer nepočítá serverový obsah.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-e761a8f2cca07c7a"></a>
### `_PendingSyncIndicatorState.build.@builder:1`

**ID:** `SYMBOL-e761a8f2cca07c7a` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:98`

```dart
(context, snapshot)
```

Při kladném počtu z watchPending zobrazí odznak; jinak text poslední synchronizace.

**Vstupy, výsledek, účinky a meze:** Chybějící data streamu nahradí prázdným počtem, nemá samostatný chybový text. Výchozí výběr je omezen 50. Klepnutí v obou větvích spouští běžný sync, nikoli nový reset pozastavených položek.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-8c44e1d5dacd9593"></a>
### `_PendingSyncIndicatorState.build.@builder:1.@onTap:1`

**ID:** `SYMBOL-8c44e1d5dacd9593` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:105`

```dart
()
```

Spustí běžný sync po stisku odznaku.

**Vstupy, výsledek, účinky a meze:** Síťová orchestrace služby; bez resetu attempts. Výslovné obnovení odmítnutých je jiná akce v panelu pozornosti.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-7183abc36fc879ba"></a>
### `_PendingSyncIndicatorState.build.@builder:1.@onTap:2`

**ID:** `SYMBOL-7183abc36fc879ba` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:122`

```dart
()
```

Spustí běžný sync po stisku textu posledního dokončení.

**Vstupy, výsledek, účinky a meze:** Neověřuje ani neruší obsah fronty přímo. Služba může vrátit skipped/offline.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-2b820503cf84abfd"></a>
### `_PendingSyncIndicatorState._formatLastSync`

**ID:** `SYMBOL-2b820503cf84abfd` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:142`

```dart
String _formatLastSync(AppLocalizations l10n)
```

Z null vytvoří nikdy, jinak vypíše pod minutu, celé minuty do 60 nebo celé hodiny.

**Vstupy, výsledek, účinky a meze:** Používá aktuální čas při vykreslení; i budoucí poslední čas skončí ve větvi pod minutu. Čas dokončení není důkaz přenosu všech dat.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-53abb9c7dbe801d5"></a>
### `SyncPozornost`

**ID:** `SYMBOL-53abb9c7dbe801d5` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:151`

```dart
class SyncPozornost
```

Nese šest kategorií upozornění fronty a odmítnutých glykémií/dávek.

**Vstupy, výsledek, účinky a meze:** Čistý souhrn, neslouží jako počet všech pacientských událostí. Vykonán původní Dart včetně továrny, getterů a textů.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-ee7f29ea86c898a9"></a>
### `SyncPozornost.new`

**ID:** `SYMBOL-ee7f29ea86c898a9` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:165`

```dart
const SyncPozornost({
    this.katalog = 0,
    this.historie = 0,
    this.nejdeOdeslat = 0,
    this.glykemie = 0,
    this.davky = 0,
    this.vazby = 0,
  })
```

Vytvoří souhrn s nulami ve všech šesti polích, pokud nejsou předány.

**Vstupy, výsledek, účinky a meze:** Const nosič bez validace nezápornosti. Vstupy normálně pocházejí z DAO count/stream.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-565fdbbe5e80e931"></a>
### `SyncPozornost.z`

**ID:** `SYMBOL-565fdbbe5e80e931` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:174`

```dart
factory SyncPozornost.z(
    Iterable<SyncQueueRow> radky, {
    int glykemie = 0,
    int davky = 0,
  })
```

Roztřídí předvybrané frontové řádky v pořadí aktivní vazba, jiná aktivní dlouho čekající, blokovaný katalog, ostatní blokovaná historie.

**Vstupy, výsledek, účinky a meze:** Stáří neověřuje znovu; očekává watchVyzadujePozornost. Počty odmítnutých glykémií/dávek připojí odděleně. Stejná událost může být vidět jako odmítnutá dávka a čekající vazba; nejde o deduplikovaný počet událostí. V současné ikoně vstup glykemie již představuje jen nepotvrzené klíče; starší komentář zmiňující přímý watchPocetOdmitnutych nepopisuje dnešního volajícího.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-b3faaad97a50d4be"></a>
### `SyncPozornost.celkem`

**ID:** `SYMBOL-b3faaad97a50d4be` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:233`

```dart
int get celkem
```

Sečte všech šest kategorií.

**Vstupy, výsledek, účinky a meze:** Čistý součet. Určuje viditelnost ikony, nikoli množství dat ani závažnost.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-a2c2ef7db7eafd50"></a>
### `SyncPozornost.odkazNaHistorii`

**ID:** `SYMBOL-a2c2ef7db7eafd50` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:236`

```dart
bool get odkazNaHistorii
```

Vrátí true při historii, dlouhém čekání, odmítnutých dávkách nebo aktivních vazbách.

**Vstupy, výsledek, účinky a meze:** Samotná glykémie nebo katalog tuto volbu nezapne. Panel tak u pouze odmítnuté glykémie nemusí nabídnout odkaz do Deníku.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-1eb36021a10596d7"></a>
### `SyncPozornost.radky`

**ID:** `SYMBOL-1eb36021a10596d7` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:240`

```dart
List<String> radky(AppLocalizations l10n)
```

Vytvoří neprázdné kategorie v pořadí katalog, historie, sedmidenní čekání, vazby, dávky, glykémie.

**Vstupy, výsledek, účinky a meze:** Čisté lokalizované texty; prahy bere z DAO konstant. Stejné řádky slouží tooltipu i panelu.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-511465a59619c84d"></a>
### `SyncPozornost.popis`

**ID:** `SYMBOL-511465a59619c84d` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:258`

```dart
String popis(AppLocalizations l10n)
```

Spojí souhrnné řádky novým řádkem.

**Vstupy, výsledek, účinky a meze:** Čistý text. Tooltip neobsahuje jednotlivé podrobné záznamy.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-3b695be26c96b057"></a>
### `SyncPozornostIkona`

**ID:** `SYMBOL-3b695be26c96b057` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:262`

```dart
class SyncPozornostIkona
```

Varovná ikona s panelem podrobností a opravnými vstupy.

**Vstupy, výsledek, účinky a meze:** Při chybějící databázi nebo nulovém souhrnu se nezobrazí. Vlastní stav obnovuje stáří po 15 minutách.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-d0282fc00fe89baf"></a>
### `SyncPozornostIkona.new`

**ID:** `SYMBOL-d0282fc00fe89baf` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:267`

```dart
const SyncPozornostIkona({super.key})
```

Vytvoří ikonový widget s volitelným klíčem.

**Vstupy, výsledek, účinky a meze:** Const konfigurace. Nepokouší se o odeslání dat.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-a42aafcaae5d5d33"></a>
### `SyncPozornostIkona.createState`

**ID:** `SYMBOL-a42aafcaae5d5d33` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:275`

```dart
State<SyncPozornostIkona> createState()
```

Vytvoří stav streamů, časovače a panelu.

**Vstupy, výsledek, účinky a meze:** Bez přímého I/O. Inicializace následuje v initState.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-34a88fb4c8cdd865"></a>
### `_SyncPozornostIkonaState`

**ID:** `SYMBOL-34a88fb4c8cdd865` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:279`

```dart
class _SyncPozornostIkonaState
```

Spravuje frontu pozornosti, klíče odmítnutých glykémií, počet dávek a lokální potvrzení.

**Vstupy, výsledek, účinky a meze:** Vlastní tři streamy, množinu _potvrzene a timer obnovy hranice. Reaguje na návrat aplikace do popředí. Glykémie přicházejí jako klíče, dávky jako počet; jen glykémie se filtrují potvrzovací množinou. Životní cyklus widgetu není samostatnou ochranou změny účtu.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-4f9790d86d311f77"></a>
### `_SyncPozornostIkonaState.initState`

**ID:** `SYMBOL-4f9790d86d311f77` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:291`

```dart
void initState()
```

Založí streamy a spustí načtení uložených potvrzení.

**Vstupy, výsledek, účinky a meze:** Po super a _zalozStream zavolá unawaited(_nactiPotvrzene). Je-li frontový stream dostupný, přidá WidgetsBindingObserver a patnáctiminutový Timer.periodic. Načtení preferencí probíhá i bez DB, ale ikona se bez streamu nezobrazí. Nevytváří pozdější sledování registrace DB.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-df27755cf6b923b5"></a>
### `_SyncPozornostIkonaState.initState.@periodic:1`

**ID:** `SYMBOL-df27755cf6b923b5` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:304`

```dart
(_)
```

Vyvolá obnovení streamů při každém tiknutí.

**Vstupy, výsledek, účinky a meze:** Neodesílá frontu. Může zviditelnit položky, které mezitím zestárly.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-d915296c3f2d358e"></a>
### `_SyncPozornostIkonaState._zalozStream`

**ID:** `SYMBOL-d915296c3f2d358e` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:309`

```dart
void _zalozStream()
```

Připojí frontovou pozornost, odmítnuté klíče glykémie a počet dávek.

**Vstupy, výsledek, účinky a meze:** Jen při registrované AppDatabase získá watchVyzadujePozornost, watchKliceOdmitnutych a watchPocetNeodeslatelnych. Nečte síť a v této metodě nenačítá potvrzení z preferencí. Streamy se vytvářejí z aktuální databáze poskytované registrací.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-3d44af33d7401cb3"></a>
### `_SyncPozornostIkonaState._nactiPotvrzene`

**ID:** `SYMBOL-3d44af33d7401cb3` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:319`

```dart
Future<void> _nactiPotvrzene()
```

Načte místně uložené potvrzení do stavu stále připojené ikony.

**Vstupy, výsledek, účinky a meze:** Čeká na SharedPreferences.getInstance, přes helper přečte množinu a při mounted provede setState. Výjimka získání instance se pouze vypíše a starý stav zůstane; chyba getStringList uvnitř helperu se změní na prázdnou množinu bez výjimky pro tuto metodu. Po dispose nepřepíše UI. Vykonáno s RAM úložištěm a stavem; žádná uživatelská chybová zpráva.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-120de1632a262983"></a>
### `_SyncPozornostIkonaState._nactiPotvrzene.@setState:1`

**ID:** `SYMBOL-120de1632a262983` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:324`

```dart
()
```

Převezme načtenou množinu potvrzených klíčů.

**Vstupy, výsledek, účinky a meze:** Při guardu mounted přiřadí p do _potvrzene. Nezapisuje preference ani zdravotní tabulku; znovu vykreslená ikona použije nový filtr.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-659afa76228d4801"></a>
### `_SyncPozornostIkonaState._beruNaVedomi`

**ID:** `SYMBOL-659afa76228d4801` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:330`

```dart
Future<void> _beruNaVedomi(List<String> odmitnute)
```

Uloží předaný snímek odmítnutí a po dokončení obnoví potvrzovací stav.

**Vstupy, výsledek, účinky a meze:** Získá SharedPreferences, await potvrd, při mounted setState. Předává celý zachycený seznam odmítnutých klíčů, nikoli pouze dosud nepotvrzenou část. Výjimku jen loguje a zachová stav. Protože helper ignoruje false ze zápisu, návrat p může aktualizovat UI bez doložené perzistence (FIND631). Zápis může doběhnout po dispose; mounted chrání až následný setState. Dvě tyto větve vykonány nad RAM závislostmi.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-09bd2c7583bb9901"></a>
### `_SyncPozornostIkonaState._beruNaVedomi.@setState:1`

**ID:** `SYMBOL-09bd2c7583bb9901` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:336`

```dart
()
```

Převezme potvrzení vrácené ukládacím helperem.

**Vstupy, výsledek, účinky a meze:** Přiřadí novou množinu do _potvrzene. Samotný callback nemá další ověření bool zápisu, generace účtu ani skutečného přijetí glykémie serverem.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-2b7041e582296dfb"></a>
### `_SyncPozornostIkonaState._obnovStream`

**ID:** `SYMBOL-2b7041e582296dfb` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:342`

```dart
void _obnovStream()
```

Pokud je widget připojený, znovu založí proudy v setState.

**Vstupy, výsledek, účinky a meze:** Přepočte časové hranice a obnoví UI subscriptions prostřednictvím widgetů. Volá timer a návrat aplikace do popředí.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-ee2463cf006c18a0"></a>
### `_SyncPozornostIkonaState.didChangeAppLifecycleState`

**ID:** `SYMBOL-ee2463cf006c18a0` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:347`

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

Při resumed obnoví streamy.

**Vstupy, výsledek, účinky a meze:** Jiné lifecycle stavy ignoruje. Nevytváří nové inzulinové nebo jídelní záznamy.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-baf04e8de7d4115e"></a>
### `_SyncPozornostIkonaState.dispose`

**ID:** `SYMBOL-baf04e8de7d4115e` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:352`

```dart
void dispose()
```

Zruší timer a lifecycle observer.

**Vstupy, výsledek, účinky a meze:** Uvolnění zdrojů tohoto widgetu. StreamBuilder řeší vlastní připojení ke streamům.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-b2f27783301f7c66"></a>
### `_SyncPozornostIkonaState._ukazPanel`

**ID:** `SYMBOL-b2f27783301f7c66` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:359`

```dart
Future<void> _ukazPanel(
    SyncPozornost p,
    List<SyncQueueRow> radky,
    List<String> odmitnuteGlykemie,
  )
```

Doplní lokální detaily a otevře panel se zachyceným seznamem odmítnutí.

**Vstupy, výsledek, účinky a meze:** Přijímá souhrn, frontové řádky a List\<String> odmitnuteGlykemie. Pokud lze, načte podrobnosti; chybu potlačí. Po await ověří mounted, otevře posouvatelný spodní panel. Seznam odmítnutí je snímek z okamžiku otevření, panel nemá vlastní živý odběr nových klíčů. Jeho vykreslení je staticky přezkoumané, nikoli nově spuštěné ve Flutteru.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="ui-5afc50dbb0edebf1"></a>
**Otevření dialogu `UI-5afc50dbb0edebf1`** (`showModalBottomSheet<void>`, `pending_sync_indicator.dart:376`, vlastník `_SyncPozornostIkonaState._ukazPanel`): Spodní list „vyžaduje pozornost“ (`showModalBottomSheet<void>`, `isScrollControlled: true`): titulek, řádky souhrnu (`p.radky`) a nejvýš `kPolozkyPozornostiMax` položek s typem, časem, důvodem a doporučeným krokem. Když se podrobnosti nepodaří načíst, ukážou se jen počty. Navigace z listu ho zavře a na Deník přepne větev (`goNamed`), jiné stránky otevře přes `pushNamed`.

<a id="symbol-4100c1bbe189785f"></a>
### `_SyncPozornostIkonaState._ukazPanel.@builder:1`

**ID:** `SYMBOL-4100c1bbe189785f` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:379`

```dart
(sheetContext)
```

Sestaví souhrn, nejvýše pět detailů a dostupné akce panelu.

**Vstupy, výsledek, účinky a meze:** Odkaz katalogu závisí na p.katalog, Deník na odkazNaHistorii. Při p.glykemie>0 přidá Beru na vědomí s vysvětlením zachování záznamů. Nakonec přidá výslovný retry. Detaily sync_queue nejsou úplným seznamem odmítnutých glykémií mimo tuto frontu. Potvrzení a retry jsou různé pojmenované události.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-9f5f5aa3d86f29a3"></a>
### `_SyncPozornostIkonaState._ukazPanel.@builder:1.jdi`

**ID:** `SYMBOL-9f5f5aa3d86f29a3` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:380`

```dart
void jdi(String route)
```

Zavře panel a naviguje do cílové části.

**Vstupy, výsledek, účinky a meze:** Deník přes goNamed mění kořenovou větev, katalog přes pushNamed otevře podstránku. Zabraňuje přidání druhého Deníku nad jeho kořenovou stránku.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-d4ad6334ee6f541e"></a>
### `_SyncPozornostIkonaState._ukazPanel.@builder:1.@onTap:1`

**ID:** `SYMBOL-d4ad6334ee6f541e` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:432`

```dart
()
```

Otevře katalog přes místní navigační helper.

**Vstupy, výsledek, účinky a meze:** Zavře panel, pak push katalogu. Nabízí se při kladném katalogovém počtu.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-791242466a77b0ff"></a>
### `_SyncPozornostIkonaState._ukazPanel.@builder:1.@onTap:2`

**ID:** `SYMBOL-791242466a77b0ff` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:438`

```dart
()
```

Otevře Deník přes místní navigační helper.

**Vstupy, výsledek, účinky a meze:** Zavře panel a přepne větev. Nabídku řídí odkazNaHistorii.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="ui-ack-rejected-glucose"></a>
<a id="symbol-99aca03282aaff14"></a>
### `_SyncPozornostIkonaState._ukazPanel.@builder:1.@onTap:3`

**ID:** `SYMBOL-99aca03282aaff14` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:447`

```dart
()
```

Zavře panel a spustí potvrzení zachycených odmítnutých glykémií.

**Vstupy, výsledek, účinky a meze:** Událost UI-ACK-REJECTED-GLUCOSE. Navigator.pop předchází unawaited(_beruNaVedomi(odmitnuteGlykemie)); callback nečeká na uložení ani výsledek. Nic neodesílá a nemění záznamy. Po vložení nové akce má pořadové označení onTap3 nový význam; dřívější retry je nyní onTap4.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="ui-retry-sync"></a>
<a id="symbol-46a8f854164119ac"></a>
### `_SyncPozornostIkonaState._ukazPanel.@builder:1.@onTap:4`

**ID:** `SYMBOL-46a8f854164119ac` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:455`

```dart
()
```

Zavře panel a spustí výslovné opakování odesílání.

**Vstupy, výsledek, účinky a meze:** Událost UI-RETRY-SYNC. Navigator.pop, potom unawaited(_zkusitZnovu). Není potvrzením glykémií ani prostým spuštěním běžného sync z odznaku. Tato akce dříve měla pořadové označení onTap3; její stabilní význam je retry.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-6add43a9fff8fd83"></a>
### `_SyncPozornostIkonaState._zkusitZnovu`

**ID:** `SYMBOL-6add43a9fff8fd83` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:468`

```dart
Future<void> _zkusitZnovu()
```

Zobrazí Odesílám znovu, počká na službu a vypíše výsledek; uniklou výjimku převede na stav chyba.

**Vstupy, výsledek, účinky a meze:** Messenger zachytí před await. Při jeho absenci nelze slibovat viditelnou zprávu. Výsledek je osmivteřinový snackbar. Služba i textový helper jsou izolovaně ověřeny; Flutter snackbar se při tvorbě dokumentace nespouštěl.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-cc13b639ff9b19b5"></a>
### `_SyncPozornostIkonaState._zkusitZnovu.ukaz`

**ID:** `SYMBOL-cc13b639ff9b19b5` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:474`

```dart
void ukaz(String text)
```

Skryje dosavadní snackbar a zobrazí daný text na osm sekund.

**Vstupy, výsledek, účinky a meze:** Pouze UI účinek, pokud messenger existuje. Použije se před i po běhu služby.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-f7685fcf8412d913"></a>
### `_SyncPozornostIkonaState.build`

**ID:** `SYMBOL-f7685fcf8412d913` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:498`

```dart
Widget build(BuildContext context)
```

Připojí seznam odmítnutých klíčů a proud počtu dávek.

**Vstupy, výsledek, účinky a meze:** Bez frontového streamu vrátí SizedBox.shrink. Jinak vnoří StreamBuilder<List\<String>> a StreamBuilder\<int>; jejich data předá _ikona. Nezobrazuje samostatný error panel, nepředpokládá společnou transakci tří proudů.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-3380ada17adce123"></a>
### `_SyncPozornostIkonaState.build.@builder:1`

**ID:** `SYMBOL-3380ada17adce123` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:505`

```dart
(context, glykemieSnap)
```

Předá aktuální seznam klíčů do vrstvy sledující dávky.

**Vstupy, výsledek, účinky a meze:** glykemieSnap.data je List\<String>?; nejde už o int počtu odmítnutí. Chybějící seznam se změní na prázdný až v _ikona.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-fa33b90d9a486580"></a>
### `_SyncPozornostIkonaState.build.@builder:1.@builder:1`

**ID:** `SYMBOL-fa33b90d9a486580` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:507`

```dart
(context, davkySnap)
```

Předá frontový stream, nullable klíče a nullable počet dávek.

**Vstupy, výsledek, účinky a meze:** Deleguje na _ikona bez klasifikace a zápisů. Změny jednotlivých proudů mohou přicházet v různých okamžicích.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-e854cb25495bf19d"></a>
### `_SyncPozornostIkonaState._ikona`

**ID:** `SYMBOL-e854cb25495bf19d` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:513`

```dart
Widget _ikona(
    Stream<List<SyncQueueRow>> stream,
    List<String>? glykemie,
    int? davky,
  )
```

Připojí frontu a připraví filtr odmítnutých glykémií.

**Vstupy, výsledek, účinky a meze:** Null glykemie nahradí prázdným seznamem odmitnute a předá jej uzávěru StreamBuilderu. Samotný tok se znovu neodesílá. Seznam se později používá jak pro počet, tak při otevření panelu.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-80bfa5d29883034a"></a>
### `_SyncPozornostIkonaState._ikona.@builder:1`

**ID:** `SYMBOL-80bfa5d29883034a` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:521`

```dart
(context, snap)
```

Vytvoří souhrn s dosud nepotvrzenými glykémiemi a zobrazí ikonu.

**Vstupy, výsledek, účinky a meze:** Prázdná fronta při null; glykemie=nepotvrzenych(odmitnute,_potvrzene), davky??0. Při celkem<=0 nic nekreslí, jinak tooltip a ikona barvy error. Chyba streamu se nezobrazí samostatně. Stejný souhrn se předává panelu. Při nové odmítnuté identitě se počet znovu zvýší.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).

<a id="symbol-806fb6519e539aeb"></a>
### `_SyncPozornostIkonaState._ikona.@builder:1.@onPressed:1`

**ID:** `SYMBOL-806fb6519e539aeb` · **Umístění:** `mobile/lib/presentation/widgets/pending_sync_indicator.dart:539`

```dart
()
```

Otevře panel se stejným souhrnem, řádky a seznamem odmítnutých identit.

**Vstupy, výsledek, účinky a meze:** Předává odmitnute včetně již potvrzených současných klíčů; panel si je zachová pro případné nové potvrzení. Nepřenáší je na server.

**Souvislosti:** [Pravidla fronty](../../technika/fronta-a-opakovani.md), [lokální potvrzení odmítnutí a jeho chyby](../../technika/glykemie-uloziste-a-odmitnuti.md), [uživatelský postup](../../uzivatel/synchronizace.md).
