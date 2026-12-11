# Synchronizace časového pásma: úplná reference

[Reference](../README.md) · [Systémový tok a pravidla](../../technika/casove-pasmo-telefon-profil.md) · [Profil](../../uzivatel/karta-pacienta.md)

Zdroj `mobile/lib/core/services/timezone_sync_service.dart` obsahuje 40 popsaných jednotek: 17 původních (detekce, synchronizace profilu, brzda návratu), 20 pro upozornění na změnu pásma a pásmo hlášené Androidem, 2 nové z revize `1e4d0536` pro tiché převzetí pásma se stejným posunem ([pasmaSeStejnymPosunem](#symbol-94944c15aa271005), [_zrusCekajici](#symbol-bf3db95a6cf7a306)) a 1 z opravy K-R5V-1 pro jednorázové načtení databáze pásem ([zajistiDatabaziPasem](#symbol-4e15d9e83691c818)). Dialog **Změnilo se časové pásmo** v `mobile/lib/presentation/widgets/zmena_pasma_dialog.dart` má šest karet v [samostatném oddílu](#dialog-zmeny-pasma); napojení na hlavní rámec popisuje [reference rámce](hlavni-ramec.md#symbol-b2e77d58d4836493). Každá jednotka má vlastní významovou kartu; nejde o nezávislé veřejné operace. Konkrétní zdrojové otisky a interní historie patří do manifestu, stav sestavení a nasazení do [evidence vydání](../../zmeny/vydani.md#run5-nenasazeno): upozornění, pásmo z Androidu i tiché převzetí ve vydaném APK 1.41.0+55 nejsou; má je druhé sestavení APK 1.42.0+56 z 31. října ve 20:52 (revize `d196d863`, majitel hlásí instalaci 1. listopadu), vydané APK 1.44.0+58 i APK 1.46.0+60 nainstalované u majitele 12. 11. 2026. Oprava K-R5V-1 (`zajistiDatabaziPasem`, revize `5b19dbe7`) je ve vydaném APK 1.44.0+58 i v APK 1.46.0+60.

**Kontrola:** celé tělo obou souborů v revizi `1d4fc0e2` (31. října 2026) a celé tělo služby v revizi `1e4d0536` (N-1: tiché převzetí pásma se stejným posunem; dialog se nezměnil), rozdíl proti dříve přezkoumané revizi, konkrétní volající a obsluha kanálu `timeZoneId` v `MainActivity.kt`. Karty, jejichž tělo se nezměnilo, mají jen novou pozici. Všechny níže uvedené příklady jsou `NOT_EXECUTED`; zařízení, síť, aplikace ani její test nebyly spuštěny. Uvedený účel a chyby jsou zdrojové kontrakty, nikoli klinické schválení. [Návod pro uživatele](../../uzivatel/zmena-casoveho-pasma.md) popisuje dialog z pohledu uživatele.


<a id="symbol-495d29b32368134e"></a>
## kTzZmenaCekajiciZKey

ID `SYMBOL-495d29b32368134e`; zdrojový rozsah 54–54.

```dart
const String kTzZmenaCekajiciZKey = 'tz_zmena_cekajici_z'
```

**Účel:** Pojmenuje trvalé místo, kde čeká dosavadní pásmo nepotvrzeného upozornění na změnu, aby přežilo zabití aplikace.

**Vstupy:** Žádné; literál tz_zmena_cekajici_z.

**Výstup:** String klíče; hodnota pod ním je IANA název naposledy serverem potvrzeného pásma v okamžiku zjištění změny.

**Postup:** Konstanta bez logiky.

**Vedlejší účinky:** Sama nic nezapisuje. Zapisuje _zaznamenejZmenu, maže potvrdUpozorneni, návratová větev _sync a _zrusCekajici, čte nactiCekajiciZmenu a _zaznamenejZmenu.

**Chyby a meze:** Klíč je instalační, ne podle účtu; v přečteném úklidu účtu ani v jeho prefixech není.

**Volající a závislosti:** _zaznamenejZmenu, potvrdUpozorneni, _sync, nactiCekajiciZmenu, _zrusCekajici.

**Čas a souběh:** Bez času a souběhu.

**Příklady:** `TZU-01`, `TZU-15`, `TZU-18` v [tabulce scénářů](#priklady).

<a id="symbol-51522caa7eac3100"></a>
## kTzZmenaCekajiciNaKey

ID `SYMBOL-51522caa7eac3100`; zdrojový rozsah 57–57.

```dart
const String kTzZmenaCekajiciNaKey = 'tz_zmena_cekajici_na'
```

**Účel:** Pojmenuje trvalé místo pro pásmo „kam“ nepotvrzeného upozornění.

**Vstupy:** Žádné; literál tz_zmena_cekajici_na.

**Výstup:** String klíče; hodnota je IANA název, který telefon ohlásil jako nové pásmo.

**Postup:** Konstanta bez logiky.

**Vedlejší účinky:** Sama nic nezapisuje. Jeho přítomnost rozhoduje, zda potvrzení ze dřívějška potlačí nové upozornění.

**Chyby a meze:** Instalační klíč bez identity účtu.

**Volající a závislosti:** _zaznamenejZmenu (čte a zapisuje), _sync (čte, maže), potvrdUpozorneni (čte, maže), nactiCekajiciZmenu (čte), _zrusCekajici (čte, maže).

**Čas a souběh:** Bez času a souběhu.

**Příklady:** `TZU-01`, `TZU-06`, `TZU-20` v [tabulce scénářů](#priklady).

<a id="symbol-3ef19afd2801d4fe"></a>
## kTzZmenaPotvrzenoNaKey

ID `SYMBOL-3ef19afd2801d4fe`; zdrojový rozsah 61–61.

```dart
const String kTzZmenaPotvrzenoNaKey = 'tz_zmena_potvrzeno_na'
```

**Účel:** Zabrání opakovanému zobrazení téže potvrzené změny při každém návratu do popředí.

**Vstupy:** Žádné; literál tz_zmena_potvrzeno_na.

**Výstup:** String klíče; hodnota je cílové pásmo posledního „Rozumím“.

**Postup:** Konstanta bez logiky.

**Vedlejší účinky:** Zapisuje jen potvrdUpozorneni; čte _zaznamenejZmenu. Nikdy se nemaže.

**Chyby a meze:** Instalační klíč bez identity účtu; zůstává i po přepnutí účtu.

**Volající a závislosti:** potvrdUpozorneni, _zaznamenejZmenu.

**Čas a souběh:** Bez času a souběhu.

**Příklady:** `TZU-02`, `TZU-09` v [tabulce scénářů](#priklady).

<a id="symbol-6a372a4d39dc0ba1"></a>
## ZmenaPasma

ID `SYMBOL-6a372a4d39dc0ba1`; zdrojový rozsah 79–105.

```dart
@immutable
class ZmenaPasma
```

**Účel:** Nese dosavadní pásmo, nové pásmo a případný rozdíl místních hodin mezi službou a dialogem.

**Vstupy:** Pole z, na (String) a posunMinut (int?).

**Výstup:** Hodnotový objekt; rovnost a hash podle všech tří polí.

**Postup:** Datová třída bez vlastní logiky kromě rovnosti, hashe a textové podoby.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nevaliduje IANA názvy ani to, že z a na se liší.

**Volající a závislosti:** Vytvářejí ji nactiCekajiciZmenu a _zaznamenejZmenu; nese ji cekajiciZmena; zobrazuje ZmenaPasmaDialog.

**Čas a souběh:** Neměnná instance; sdílení mezi listenery je bezpečné.

**Příklady:** `TZU-01` v [tabulce scénářů](#priklady).

<a id="symbol-a636e9a520018795"></a>
## ZmenaPasma.new

ID `SYMBOL-a636e9a520018795`; zdrojový rozsah 80–80.

```dart
const ZmenaPasma({required this.z, required this.na, this.posunMinut})
```

**Účel:** Uloží odkud, kam a posun bez dalšího výpočtu.

**Vstupy:** z: String povinné; na: String povinné; posunMinut: int? (null = posun nejde spočítat).

**Výstup:** Nová konstantní instance.

**Postup:** Přímé přiřazení polí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez validace; prázdné řetězce filtrují až volající.

**Volající a závislosti:** nactiCekajiciZmenu, _zaznamenejZmenu; testy.

**Čas a souběh:** Synchronní.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `z` | `String` | required | Dosavadní pásmo, naposledy potvrzené serverem. |
| `na` | `String` | required | Nové pásmo telefonu. |
| `posunMinut` | `int?` | null | Rozdíl místních hodin na − z v minutách v okamžiku vytvoření; null = řádek s posunem se v dialogu vynechá. |

**Příklady:** `TZU-10` v [tabulce scénářů](#priklady).

<a id="symbol-7b5981b0c120c635"></a>
## ZmenaPasma.==

ID `SYMBOL-7b5981b0c120c635`; zdrojový rozsah 93–98.

```dart
@override
  bool operator ==(Object other)
```

**Účel:** Umožní ValueNotifier nevyvolat posluchače, když se ukládá stejná změna se stejným posunem.

**Vstupy:** other: Object.

**Výstup:** true, je-li other ZmenaPasma se shodnými z, na i posunMinut.

**Postup:** Typová kontrola a porovnání tří polí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Stejné pásmo s jiným posunem (například po přechodu letního času) je jiná hodnota a posluchače vyvolá.

**Volající a závislosti:** ValueNotifier.value setter u cekajiciZmena; testy.

**Čas a souběh:** Synchronní.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `other` | `Object` | required | Porovnávaný objekt. |

**Příklady:** `TZU-05` v [tabulce scénářů](#priklady).

<a id="symbol-0222b980847e1d11"></a>
## ZmenaPasma.hashCode

ID `SYMBOL-0222b980847e1d11`; zdrojový rozsah 100–101.

```dart
@override
  int get hashCode
```

**Účel:** Doplní kontrakt rovnosti.

**Vstupy:** Pole z, na, posunMinut.

**Výstup:** Object.hash(z, na, posunMinut).

**Postup:** Delegace na Object.hash.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné vlastní.

**Volající a závislosti:** Kolekce a testy; produkční volání nenalezeno.

**Čas a souběh:** Synchronní.

**Příklady:** Význam se kontroluje v průchodu upozornění na změnu pásma a po samostatném přečtení delegace; vlastní runtime příklad se zde netvrdí.

<a id="symbol-b05fb579a7a99f2f"></a>
## ZmenaPasma.toString

ID `SYMBOL-b05fb579a7a99f2f`; zdrojový rozsah 103–104.

```dart
@override
  String toString()
```

**Účel:** Čitelná podoba pro logy a testy.

**Vstupy:** Pole objektu.

**Výstup:** Text 'ZmenaPasma(z → na, posunMinut min)'; null posun se vypíše jako null.

**Postup:** Interpolace řetězce.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a závislosti:** Implicitní převod na text; produkční volání nenalezeno.

**Čas a souběh:** Synchronní.

**Příklady:** Význam se kontroluje v průchodu upozornění na změnu pásma a po samostatném přečtení delegace; vlastní runtime příklad se zde netvrdí.

<a id="symbol-4e15d9e83691c818"></a>
## zajistiDatabaziPasem

ID `SYMBOL-4e15d9e83691c818`; zdrojový rozsah 115–119.

```dart
void zajistiDatabaziPasem()
```

**Účel:** Načte databázi časových pásem balíčku timezone jen jednou za běh procesu (oprava K-R5V-1).

**Vstupy:** Bez parametrů. Implicitně globální databáze pásem balíčku timezone (tz.timeZoneDatabase).

**Výstup:** void.

**Postup:** Je-li tz.timeZoneDatabase.locations prázdná, zavolá tzdata.initializeTimeZones(); jinak nedělá nic.

**Vedlejší účinky:** Jen první načtení v procesu naplní databázi pásem; podle komentáře u funkce knihovní initializeDatabase přitom nastaví globální tz.local na UTC. Další volání databázi znovu nenačítají a tz.local nemění. Bez zápisu do preferencí, sítě a logu.

**Chyby a meze:** Výjimky nezachytává; komentář u funkce říká, že chybu řeší volající vlastním try. Všechna tři produkční volání jsou uvnitř try.

**Volající a závislosti:** posunPasemMinut, pasmaSeStejnymPosunem a detectIanaTimeZone (každá na začátku svého try).

**Čas a souběh:** Synchronní, bez await a zámku. Databáze pásem a tz.local jsou globální stav isolátu; kontrola prázdnosti a načtení nejsou jedna atomická operace.

**Příklady:** Ruční očekávání, nespuštěno: první volání v procesu při prázdné databázi ji načte a tz.local je potom UTC; druhé volání už databázi nenačítá a tz.local ponechá. Souvislost s posunem a shodou pásem popisují karty [posunPasemMinut](#symbol-8600970144beccd9) a [pasmaSeStejnymPosunem](#symbol-94944c15aa271005).

<a id="symbol-8600970144beccd9"></a>
## posunPasemMinut

ID `SYMBOL-8600970144beccd9`; zdrojový rozsah 123–133.

```dart
int? posunPasemMinut(String z, String na, DateTime ted)
```

**Účel:** Dodá číslo pro řádek „Posun hodin“ v dialogu.

**Vstupy:** z, na: IANA názvy; ted: okamžik (převádí se na UTC). Implicitně zabalená databáze timezone.

**Výstup:** Minuty offsetu na minus offset z v okamžiku ted; null při neznámém názvu nebo jiné výjimce.

**Postup:** zajistiDatabaziPasem (databázi pásem načte jen poprvé); ted.toUtc(); pro obě pásma TZDateTime.from(utc, getLocation).timeZoneOffset; rozdíl v minutách.

**Vedlejší účinky:** Databázi pásem načte přes zajistiDatabaziPasem jen tehdy, když je ještě prázdná; jen toto první načtení (initializeDatabase) nastaví globální tz.local na UTC. Už načtenou databázi znovu nenačítá, takže tz.local nemění (K-R5V-1). Jinak bez zápisu a sítě.

**Chyby a meze:** Nikdy nehází; každá výjimka vede na null. Výsledek platí jen pro zadaný okamžik: kolem přechodů letního času se liší podle data.

**Volající a závislosti:** nactiCekajiciZmenu (jen když pasmaSeStejnymPosunem vrátí false), _zaznamenejZmenu (s _now()).

**Čas a souběh:** Synchronní; posun se při každém načtení z preferencí počítá znovu pro aktuální okamžik.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `z` | `String` | required | Dosavadní pásmo. |
| `na` | `String` | required | Nové pásmo. |
| `ted` | `DateTime` | required | Okamžik výpočtu; lokální i UTC DateTime určuje týž okamžik. |

**Příklady:** `TZU-01`, `TZU-05`, `TZU-10` v [tabulce scénářů](#priklady).

<a id="symbol-94944c15aa271005"></a>
## pasmaSeStejnymPosunem

ID `SYMBOL-94944c15aa271005`; zdrojový rozsah 142–162.

```dart
bool pasmaSeStejnymPosunem(String z, String na, DateTime ted)
```

**Účel:** Rozhodne, zda se dvě pásma liší jen názvem: mají stejný posun od UTC teď a v polovině ledna i července. Taková změna se pak neohlásí dialogem.

**Vstupy:** z, na: IANA názvy; ted: okamžik, převede se na UTC a jeho rok určí obě pevné sondy. Implicitně zabalená databáze timezone.

**Výstup:** bool: true, když se timeZoneOffset obou pásem shoduje ve všech třech okamžicích (ted v UTC, 15. 1. a 15. 7. ve 12:00 UTC roku ted); false při první neshodě, neznámém názvu nebo jiné výjimce.

**Postup:** zajistiDatabaziPasem (databázi pásem načte jen poprvé); getLocation(z) a getLocation(na); utc = ted.toUtc(); sondy [utc, DateTime.utc(rok, 1, 15, 12), DateTime.utc(rok, 7, 15, 12)]; pro každou porovná TZDateTime.from(sonda, pásmo).timeZoneOffset obou pásem; první rozdíl vrátí false, jinak true; catch vrátí false.

**Vedlejší účinky:** Databázi pásem načte přes zajistiDatabaziPasem jen tehdy, když je ještě prázdná; jen toto první načtení nastaví globální tz.local na UTC (initializeDatabase končí _local = _UTC, SOURCE-LOCAL-TIMEZONE-0-9-4). Už načtenou databázi znovu nenačítá, takže tz.local nemění (K-R5V-1). Jinak bez zápisu, sítě a logu.

**Chyby a meze:** Nikdy nehází; chyba nebo neznámý název vede na false, tedy na upozornění. Shoda ve třech okamžicích nedokládá shodná pravidla: pásma s jiným datem přechodu letního času mohou vyjít jako shodná (FIND-D3-934; nezávislý peer to ověřil proti pravidlům IANA mimo aplikaci: například Europe/Bucharest × Asia/Jerusalem se liší jen asi 51 hodin v roce). Pro z == na vrací true; _sync tento případ řeší dřív.

**Volající a závislosti:** TimezoneSyncService.nactiCekajiciZmenu (uložené upozornění) a TimezoneSyncService._sync (neprázdná potvrzená cache různá od detekce), obě s _now().

**Čas a souběh:** Synchronní. Výsledek závisí na okamžiku ted: v týdnech, kdy mají pásma odlišný režim letního času, vyjde false, jindy true.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `z` | `String` | required | Dosavadní pásmo (potvrzené serverem nebo uložené odkud). |
| `na` | `String` | required | Nové pásmo. |
| `ted` | `DateTime` | required | Okamžik první sondy; jeho rok v UTC určí lednovou a červencovou sondu. |

**Příklady:** `TZU-17`, `TZU-19`, `TZU-21`, `TZU-22`, `TZU-23` v [tabulce scénářů](#priklady).

<a id="symbol-1b83771cfa20f7d2"></a>
## formatujPosunPasma

ID `SYMBOL-1b83771cfa20f7d2`; zdrojový rozsah 165–173.

```dart
String formatujPosunPasma(int minut)
```

**Účel:** Jednotný zápis posunu v dialogu bez lokalizace čísla.

**Vstupy:** minut: int.

**Výstup:** „+6 h“, „-6 h“, „+5:30 h“, „0 h“; minuty se doplní na dvě číslice.

**Postup:** Znaménko podle znaménka minut (nula bez znaménka); absolutní hodnota rozdělená na hodiny a minuty; při nulových minutách jen hodiny.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Používá ASCII spojovník jako minus a dvojtečku i v anglickém a slovenském textu.

**Volající a závislosti:** ZmenaPasmaDialog.build, jen pro nenulový objekt posunu.

**Čas a souběh:** Synchronní.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `minut` | `int` | required | Posun v minutách, záporný = nové pásmo je proti dosavadnímu pozadu. |

**Příklady:** `TZU-10` v [tabulce scénářů](#priklady).

<a id="symbol-bec895320d8ea77d"></a>
## TimezoneSyncOutcome

ID `SYMBOL-bec895320d8ea77d`; zdrojový rozsah 175–197.

```dart
enum TimezoneSyncOutcome
```

**Účel:** Pojmenuje sedm větví výsledku jednoho synchronizačního pokusu.

**Vstupy:** Žádné parametry; variantu vybírá služba podle detekce, místní cache, auth a odpovědi.

**Výstup:** sent, unchanged, throttled, detectionFailed, notAuthenticated, notConfirmed nebo failed.

**Postup:** Enum sám nic nevyhodnocuje; _sync vrací šest větví a syncOnResume navíc throttled.

**Vedlejší účinky:** Samotná hodnota nic nezapisuje ani neodesílá.

**Chyby a meze:** unchanged je porovnání cache; sent není důkaz trvalého zápisu prefs, protože bool návraty setterů se nečtou. detectionFailed neznamená potvrzenou Prahu na serveru.

**Volající a závislosti:** Výsledky vracejí _sync/syncAtStartup/syncOnResume; main loguje outcome.name.

**Čas a souběh:** Enum je synchronní deklarace a jeho čtení nezakládá Future ani monitoring. Asynchronní metody služby některou z jeho hodnot vracejí po dosažení své konkrétní větve.

**Příklady:** Význam se kontroluje v odpovídajícím startovním/synchronizačním průchodu a po samostatném přečtení delegace; vlastní runtime příklad se zde netvrdí.

<a id="symbol-9d1f60a7820c8c26"></a>
## detectIanaTimeZone

ID `SYMBOL-9d1f60a7820c8c26`; zdrojový rozsah 199–291.

```dart
String? detectIanaTimeZone({
  DateTime? now,
  bool setLocal = true,
  NativniPasmo? nativni,
})
```

**Účel:** Určí IANA název pásma telefonu: přednostně pásmo hlášené Androidem, jinak podle tří offsetů zařízení; případně nastaví tz.local.

**Vstupy:** now: DateTime? nebo DateTime.now; setLocal: bool=true; nativni: NativniPasmo? (výchozí globální posledniNativniPasmo); implicitně OS offsety a zabalená databáze timezone 0.9.4.

**Výstup:** Název hlášený Androidem, je-li přijat, jinak první odpovídající název z otisku, jinak null.

**Postup:** Zajistí databázi pásem (zajistiDatabaziPasem ji načte jen poprvé), vytvoří tři sondy (t, místní 15. leden a 15. červenec ve 12 h). Nejprve zkusí id z Androidu: getLocation(id) a přijme je, sedí-li otisk všech sond nebo offset pásma v okamžiku t rovná offsetu hlášenému Androidem. Neznámé id přeskočí. Potom jako dřív preferuje Prague a Bratislava a pořadí locations.values. Bez shody při setLocal nastaví UTC a vrátí null.

**Vedlejší účinky:** Jen první načtení databáze v procesu (zajistiDatabaziPasem při prázdné databázi) nastaví tz.local na UTC, i při setLocal=false. Při už načtené databázi tz.local nemění (K-R5V-1); setLocal=true potom nalezenou zónu nastaví. Loguje nenalezení/chybu. Žádná síť ani profil.

**Chyby a meze:** Druhá podmínka (offset Androidu) přijme id i tehdy, když Dart drží starý offset procesu. Tři shody otisku dál neprokazují polohu. Bez hlášení Androidu (iOS, test, první detekce při startu) zůstává otisk s výběrem první zóny se stejnými pravidly (TZ-N5). Telefon nastavený na Europe/Bratislava nebo Europe/Berlin je s Androidem hlášen pod tímto názvem, ne jako Europe/Prague.

**Volající a závislosti:** Produkční callback detect ve TimezoneSyncService (initAtStartup, syncAtStartup po načtení Androidu, syncOnResume); testy.

**Čas a souběh:** Synchronní plnění DB a průchod kandidáty; čte globální posledniNativniPasmo bez zámku.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `now` | `DateTime?` | null→DateTime.now | Čas první sondy a rok lednové/červencové; může být i UTC. |
| `setLocal` | `bool` | true | Povolí výslovné nastavení nalezené zóny; jen první načtení databáze v procesu nastaví local na UTC i bez něj. |
| `nativni` | `NativniPasmo?` | null→posledniNativniPasmo | Pásmo hlášené Androidem; null = jen otisk offsetů. |

**Příklady:** `TZ17-01`, `TZ17-02`, `TZ17-03`, `TZ17-04`, `TZU-10`, `TZU-12` v [tabulce scénářů](#priklady).

<a id="symbol-6719243bc468ef09"></a>
## detectIanaTimeZone.@map:1

ID `SYMBOL-6719243bc468ef09`; zdrojový rozsah 232–232.

```dart
(p)
```

**Účel:** Z každé časové sondy vezme její vlastní offset.

**Vstupy:** p: DateTime z probes, včetně případného UTC now.

**Výstup:** Duration p.timeZoneOffset; žádná změna na offset kandidátní zóny.

**Postup:** Čte getter; map.toList(growable:false) materializuje tři hodnoty.

**Vedlejší účinky:** Bez zápisu nebo sítě.

**Chyby a meze:** Nevaliduje typ časové sondy, lokální/UTC režim ani jednoznačnost zóny.

**Volající a závislosti:** Pouze probes.map uvnitř detectIanaTimeZone.

**Čas a souběh:** Synchronní eager materializace při toList, výsledné pořadí odpovídá probes.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `p` | `DateTime` | required | Časová sonda, vrací její vlastní timeZoneOffset. |

**Příklady:** `TZ17-05` v [tabulce scénářů](#priklady).

<a id="symbol-03e2f680badc7543"></a>
## detectIanaTimeZone.matchesDevice

ID `SYMBOL-03e2f680badc7543`; zdrojový rozsah 234–242.

```dart
bool matchesDevice(tz.Location loc)
```

**Účel:** Porovná offset kandidátní zóny se všemi offsety sond.

**Vstupy:** loc: tz.Location; zachycené probes a deviceOffsets ve stejném pořadí.

**Výstup:** false při první neshodě, true po celé smyčce.

**Postup:** Pro každý i konstruuje TZDateTime(loc,p.year,p.month,p.day,p.hour) a porovnává timeZoneOffset s deviceOffsets[i]. Minuty/sekundy sondy nepřenáší.

**Vedlejší účinky:** Vytváří časové objekty, nic neukládá.

**Chyby a meze:** Vlastní catch nemá; vnější kandidátní try chybu zachytí. Tři sondy nejsou důkaz ekvivalence všech historických okamžiků.

**Volající a závislosti:** Nativní větev a obě smyčky kandidátů uvnitř detectIanaTimeZone.

**Čas a souběh:** Synchronní krátký průchod se zkrácením při první neshodě; zachycené seznamy během volání nemění.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `loc` | `tz.Location` | required | Kandidát offsetového otisku. |

**Příklady:** `TZ17-06` v [tabulce scénářů](#priklady).

<a id="symbol-dd0c520d93010d56"></a>
## NativniPasmo

ID `SYMBOL-dd0c520d93010d56`; zdrojový rozsah 295–303.

```dart
@immutable
class NativniPasmo
```

**Účel:** Nese IANA id a posun od UTC z platformního kanálu pro detekci a radu k restartu.

**Vstupy:** id: String, offsetMinut: int.

**Výstup:** Neměnný objekt bez vlastní rovnosti (porovnává se identita objektu).

**Postup:** Datová třída.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nevaliduje id ani rozsah posunu.

**Volající a závislosti:** Vytváří nactiNativniPasmo; čtou detectIanaTimeZone a hodinyAplikaceVeStaremPasmu.

**Čas a souběh:** Neměnná instance.

**Příklady:** `TZU-11` v [tabulce scénářů](#priklady).

<a id="symbol-be5f72995b5e0520"></a>
## NativniPasmo.new

ID `SYMBOL-be5f72995b5e0520`; zdrojový rozsah 296–296.

```dart
const NativniPasmo({required this.id, required this.offsetMinut})
```

**Účel:** Uloží id a posun.

**Vstupy:** id: String povinné; offsetMinut: int povinné.

**Výstup:** Nová instance.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez validace.

**Volající a závislosti:** nactiNativniPasmo; testy.

**Čas a souběh:** Synchronní.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `id` | `String` | required | IANA id, například America/New_York. |
| `offsetMinut` | `int` | required | Aktuální posun od UTC v minutách podle Androidu. |

**Příklady:** `TZU-11` v [tabulce scénářů](#priklady).

<a id="symbol-2b3cb6586e274eb3"></a>
## posledniNativniPasmo

ID `SYMBOL-2b3cb6586e274eb3`; zdrojový rozsah 306–306.

```dart
NativniPasmo? posledniNativniPasmo
```

**Účel:** Sdílí poslední hlášení Androidu mezi detekcí a dialogem bez nového volání kanálu.

**Vstupy:** Zapisuje jen úspěšné nactiNativniPasmo.

**Výstup:** NativniPasmo nebo null (nenačteno, iOS, starší build bez metody, neplatná odpověď).

**Postup:** Proměnná na úrovni knihovny s počáteční hodnotou null.

**Vedlejší účinky:** Žádné samostatné. Neúspěšné načtení starou hodnotu nemaže.

**Chyby a meze:** Může být zastaralé: po neúspěchu kanálu zůstává předchozí hlášení. Při spuštění aplikace je null, takže initAtStartup detekuje jen otiskem.

**Volající a závislosti:** detectIanaTimeZone (výchozí nativni), hodinyAplikaceVeStaremPasmu; zapisuje nactiNativniPasmo.

**Čas a souběh:** Globální stav isolátu bez zámku.

**Příklady:** `TZU-11`, `TZU-12` v [tabulce scénářů](#priklady).

<a id="symbol-4a08beebfe6165d3"></a>
## nactiNativniPasmo

ID `SYMBOL-4a08beebfe6165d3`; zdrojový rozsah 310–324.

```dart
Future<NativniPasmo?> nactiNativniPasmo()
```

**Účel:** Získá skutečné id pásma místo první zóny se stejnými pravidly (TZ-N5) a posun, který Android zná hned po změně pásma (TZ-N6).

**Vstupy:** Platformní kanál com.glucobite/util, metoda timeZoneId. Android vrací mapu id = TimeZone.getDefault().id a offsetMs = getOffset(teď). [Obsluha v MainActivity](../android/main-activity.md#symbol-6b6ec3125362a614).

**Výstup:** NativniPasmo s offsetMinut = offsetMs celočíselně děleno 60 000, nebo null.

**Postup:** invokeMapMethod; id musí být neprázdný String a offsetMs číslo, jinak null. Úspěch uloží do posledniNativniPasmo.

**Vedlejší účinky:** Platformní volání bez sítě; zápis globální proměnné; log při chybě.

**Chyby a meze:** Nikdy nehází: MissingPluginException (iOS, test, starší build) i jiné chyby vedou na null a log.

**Volající a závislosti:** Produkční callback nactiNativni služby přes _obnovNativni (syncAtStartup, syncOnResume).

**Čas a souběh:** Asynchronní; souběžná volání mohou přepsat globální proměnnou v libovolném pořadí.

**Příklady:** `TZU-11`, `TZU-12` v [tabulce scénářů](#priklady).

<a id="symbol-a6c177f3064120ab"></a>
## hodinyAplikaceVeStaremPasmu

ID `SYMBOL-a6c177f3064120ab`; zdrojový rozsah 329–333.

```dart
bool hodinyAplikaceVeStaremPasmu({DateTime? now})
```

**Účel:** Rozhodne, zda dialog připojí radu, že se časy v aplikaci srovnají až po novém spuštění.

**Vstupy:** now: DateTime? (výchozí DateTime.now()); globální posledniNativniPasmo.

**Výstup:** false bez hlášení Androidu; jinak true při rozdílu offsetMinut a now.timeZoneOffset v minutách.

**Postup:** Porovnání dvou celých čísel minut.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Používá poslední uložené hlášení, které může být starší než aktuální stav. Projekt uvádí, že Dart drží posun z doby spuštění procesu; zde nebylo ověřeno na zařízení.

**Volající a závislosti:** ZmenaPasmaDialog.build při každém sestavení.

**Čas a souběh:** Synchronní.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `now` | `DateTime?` | null→DateTime.now() | Okamžik, jehož timeZoneOffset představuje posun Dartu. |

**Příklady:** `TZU-11` v [tabulce scénářů](#priklady).

<a id="symbol-7f3b548f06328006"></a>
## TimezoneSyncService

ID `SYMBOL-7f3b548f06328006`; zdrojový rozsah 335–620.

```dart
class TimezoneSyncService
```

**Účel:** Vlastní detekovanou zónu, čas poslední kontroly a poslední id z Androidu; koordinuje potvrzení profilu a upozornění na změnu pásma.

**Vstupy:** Závislosti detect/updateProfile/isAuthenticated/now/nactiNativni, interval; singleton nebo přímo vytvořená instance.

**Výstup:** Instance s lokálním getterem, startovní detekcí, dvěma async sync cestami, načtením, potvrzením a zrušením upozornění; statický signál cekajiciZmena.

**Postup:** Uchovává _detected, _lastResumeCheck a _posledniNativniId; operace deleguje metodám a callbackům.

**Vedlejší účinky:** Metody mohou měnit tz.local (detekce nastavuje zónu; jen první načtení databáze pásem v procesu ji přepne na UTC), SharedPreferences (včetně zápisu a mazání klíčů upozornění), signál cekajiciZmena, globální hlášení Androidu, profil a log; samotná deklarace třídy nic nespouští.

**Chyby a meze:** Nemá účetní generaci, cancel, vlastní mutex, timeout ani periodický timer. Potvrzovací klíč ani klíče upozornění nejsou podle účtu. Služba nikdy nemění poměry ICR/ISF ani nastavení dávky.

**Volající a závislosti:** main init/startup wrapper a MainScaffold (lifecycle resumed, post-frame načtení upozornění, potvrzení z dialogu); DI callbacky přes ProfileRepository/AuthRepository; platformní kanál com.glucobite/util.

**Čas a souběh:** Sdílená instance v isolátu může obsluhovat souběžné Futures; lokální čas throttle není stav serveru.

**Příklady:** Význam se kontroluje v průchodu upozornění na změnu pásma a po samostatném přečtení delegace; vlastní runtime příklad se zde netvrdí.

<a id="symbol-3107ac1e1cc74914"></a>
## TimezoneSyncService.production

ID `SYMBOL-3107ac1e1cc74914`; zdrojový rozsah 336–345.

```dart
TimezoneSyncService.production()
      : this(
          detect: () => detectIanaTimeZone(),
          nactiNativni: nactiNativniPasmo,
          updateProfile: (fields) =>
              GetIt.instance<ProfileRepository>().updateProfile(fields),
          isAuthenticated: () =>
              GetIt.instance<AuthRepository>().isAuthenticated,
        )
```

**Účel:** Sestaví službu s produkčními callbacky pro detekci, pásmo z Androidu, profil a auth.

**Vstupy:** Žádné explicitní parametry; výchozí now a interval dodá delegovaný konstruktor.

**Výstup:** Nová TimezoneSyncService, nikoli okamžitý sync.

**Postup:** Předá tři closures a tear-off nactiNativniPasmo do this(...); GetIt lookup je až uvnitř callbacku při jeho vyvolání.

**Vedlejší účinky:** Samotná konstrukce nečte prefs, síť, platformní kanál ani DI registraci.

**Chyby a meze:** Chybějící DI registrace se projeví při pozdějším callbacku; z konstruktoru není záruka dostupné autentizace. Na iOS kanál neexistuje a načtení vrací null.

**Volající a závislosti:** Lazy getter instance; případně přímý konstruktorový volající.

**Čas a souběh:** Synchronní vytvoření; callbacky se nevolají automaticky ani periodicky.

**Příklady:** Význam se kontroluje v průchodu upozornění na změnu pásma a po samostatném přečtení delegace; vlastní runtime příklad se zde netvrdí.

<a id="symbol-75f35b45e93e9058"></a>
## TimezoneSyncService.production.@detect:1

ID `SYMBOL-75f35b45e93e9058`; zdrojový rozsah 339–339.

```dart
()
```

**Účel:** Připojí skutečný detektor jako injektovanou závislost služby.

**Vstupy:** Žádné explicitní parametry; použije default now, setLocal=true a nativni=posledniNativniPasmo detektoru.

**Výstup:** String? z detectIanaTimeZone.

**Postup:** Přímo zavolá detektor a vrátí jeho hodnotu.

**Vedlejší účinky:** Delegovaný detektor inicializuje timezone DB/tz.local a může logovat.

**Chyby a meze:** Nemá vlastní catch; spoléhá na catch detektoru, případně catch resume. Výsledek závisí na tom, zda bylo před voláním načteno pásmo z Androidu.

**Volající a závislosti:** initAtStartup, syncAtStartup (po načtení Androidu) a syncOnResume jej volají jako _detect.

**Čas a souběh:** Synchronní delegace; čas i globální hlášení Androidu čte až při volání, nikoli konstrukci.

**Příklady:** Význam se kontroluje v průchodu upozornění na změnu pásma a po samostatném přečtení delegace; vlastní runtime příklad se zde netvrdí.

<a id="symbol-6f48328b2d9db290"></a>
## TimezoneSyncService.production.@updateProfile:1

ID `SYMBOL-6f48328b2d9db290`; zdrojový rozsah 341–342.

```dart
(fields)
```

**Účel:** Předá synchronizační mapu aktuálnímu ProfileRepository.

**Vstupy:** fields: `Map<String,dynamic>`, u této služby {timezone:tzName}; GetIt registrace ProfileRepository.

**Výstup:** `Future<Map<String,dynamic>>` odpovědi aktualizace.

**Postup:** Při vyvolání vyhledá repository a vrátí jeho updateProfile(fields).

**Vedlejší účinky:** Repository→ProfileApiClient provádí Dio PUT /api/v1/profile.

**Chyby a meze:** Lookup, HTTP, převod těla či null body mohou selhat; callback nezachytává, _sync je převádí na failed.

**Volající a závislosti:** _sync při odlišné cache a kladném auth; nepřímá vazba přes injektovaný _updateProfile.

**Čas a souběh:** Async I/O je delegované; callback nepřidává vlastní timeout, retry, účetní pin ani zámek.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `fields` | `Map<String,dynamic>` | required | Stejný payload předaný PUT profilu. |

**Příklady:** Význam se kontroluje v odpovídajícím startovním/synchronizačním průchodu a po samostatném přečtení delegace; vlastní runtime příklad se zde netvrdí.

<a id="symbol-5243571331b8d559"></a>
## TimezoneSyncService.production.@isAuthenticated:1

ID `SYMBOL-5243571331b8d559`; zdrojový rozsah 343–344.

```dart
()
```

**Účel:** Připojí zjištění přítomnosti přístupového tokenu.

**Vstupy:** Žádné explicitní parametry; GetIt registrace AuthRepository a jeho tokenové úložiště.

**Výstup:** `Future<bool>` z isAuthenticated.

**Postup:** Při volání vyhledá repository; přečtený getter AuthRepositoryImpl vrací token!=null.

**Vedlejší účinky:** Deleguje čtení tokenového úložiště. AuthStorage.getAccessToken může při migraci zapsat chybějící tokeny do trezoru a ve finally odstranit stará preference zrcadla; při zachycené PlatformException může jmenovitě uklidit auth klíče a zapsat diagnostické razítko. Není to nové ověření tokenu serverem.

**Chyby a meze:** true není záruka neexpirovaného či serverem přijatého tokenu; lookup/čtení mohou selhat a _sync je zachytí.

**Volající a závislosti:** _sync po neúspěchu rychlé cache shody, před PUT.

**Čas a souběh:** Future se čeká, ale účet se po čtení až do odpovědi nezamyká.

**Příklady:** Význam se kontroluje v odpovídajícím startovním/synchronizačním průchodu a po samostatném přečtení delegace; vlastní runtime příklad se zde netvrdí.

<a id="symbol-d925b511e24ebecb"></a>
## TimezoneSyncService.new

ID `SYMBOL-d925b511e24ebecb`; zdrojový rozsah 347–360.

```dart
TimezoneSyncService({
    required String? Function() detect,
    required Future<Map<String, dynamic>> Function(Map<String, dynamic> fields)
        updateProfile,
    required Future<bool> Function() isAuthenticated,
    DateTime Function()? now,
    this.resumeCheckInterval = const Duration(minutes: 5),
    Future<NativniPasmo?> Function()? nactiNativni,
  })  : _detect = detect,
        _nactiNativni = nactiNativni,
        _updateProfile = updateProfile,
        _isAuthenticated = isAuthenticated,
        _now = now ?? DateTime.now
```

**Účel:** Uloží přesně dodané závislosti a nastavení intervalu.

**Vstupy:** Povinné detect, updateProfile, isAuthenticated; volitelné now, resumeCheckInterval=5min a nactiNativni (null = bez Androidu).

**Výstup:** Instance s _detected, _lastResumeCheck a _posledniNativniId rovnými null.

**Postup:** Přiřadí callbacky; pro chybějící now uloží tear-off DateTime.now.

**Vedlejší účinky:** Callbacky nevyvolává, neposílá síť ani neplánuje úlohu.

**Chyby a meze:** Nevaliduje kladný interval ani chování callbacků. Bez nactiNativni se chová jako před TZ-N5/N6 (jen otisk a pevná brzda).

**Volající a závislosti:** Produkční delegující konstruktor a testovací/přímí volající.

**Čas a souběh:** Synchronní vytvoření; nastavení intervalu samo nespouští detekci každých 5 min.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `detect` | `String? Function()` | required | Synchronní detektor. |
| `updateProfile` | `Future<Map<String,dynamic>> Function(Map<String,dynamic>)` | required | Aktualizace profilu, očekává mapu odpovědi. |
| `isAuthenticated` | `Future<bool> Function()` | required | Předběžný auth guard, produkčně přítomnost tokenu. |
| `now` | `DateTime Function()?` | null→DateTime.now tear-off | Hodiny pro interval kontrol a výpočet posunu upozornění. |
| `resumeCheckInterval` | `Duration` | Duration(minutes:5) | Minimální odstup kontrol, bez validace kladnosti. |
| `nactiNativni` | `Future<NativniPasmo?> Function()?` | null | Načtení pásma z Androidu; null vypne nativní cestu. |

**Příklady:** `TZ17-07` v [tabulce scénářů](#priklady).

<a id="symbol-59546ab6024809cc"></a>
## TimezoneSyncService.instance

ID `SYMBOL-59546ab6024809cc`; zdrojový rozsah 364–366.

```dart
static TimezoneSyncService get instance
```

**Účel:** Vrátí nebo líně vytvoří sdílenou instanci služby.

**Vstupy:** Žádné parametry; statické nullable _instance.

**Výstup:** Stávající nebo nová produkční instance.

**Postup:** _instance ??= TimezoneSyncService.production().

**Vedlejší účinky:** První přístup uloží odkaz do statického pole; nespouští sync.

**Chyby a meze:** Neodděluje účty a nemá disposal. Instance sdílí stav jen v daném isolátu.

**Volající a závislosti:** main wrappery a MainScaffold; může jej použít libovolný volající služby.

**Čas a souběh:** Synchronní lazy inicializace; in-flight Futures staré instance po pozdějším override nezruší.

**Příklady:** `TZ17-08` v [tabulce scénářů](#priklady).

<a id="symbol-e30b8eb72671d1d9"></a>
## TimezoneSyncService.overrideInstance

ID `SYMBOL-e30b8eb72671d1d9`; zdrojový rozsah 368–371.

```dart
@visibleForTesting
  static void overrideInstance(TimezoneSyncService? value)
```

**Účel:** Vymění singleton pro řízené prostředí.

**Vstupy:** value: TimezoneSyncService?; null znamená příští lazy produkční konstrukci.

**Výstup:** void.

**Postup:** Přiřadí _instance=value.

**Vedlejší účinky:** Změní sdílený odkaz, žádné prefs/HTTP/časovač.

**Chyby a meze:** @visibleForTesting není runtime přístupová ochrana. Nenuluje data starého objektu ani neodvolává jeho rozběhnuté callbacky.

**Volající a závislosti:** Testovací volající; v prohledaném produkčním lib není konkrétní volání.

**Čas a souběh:** Synchronní přepsání reference; dokončení dříve zahájené operace na starém objektu pokračuje.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `value` | `TimezoneSyncService?` | required nullable | Nová sdílená instance nebo null pro novou lazy produkční. |

**Příklady:** `TZ17-09` v [tabulce scénářů](#priklady).

<a id="symbol-df789a9dee4dc3cc"></a>
## TimezoneSyncService._obnovNativni

ID `SYMBOL-df789a9dee4dc3cc`; zdrojový rozsah 382–391.

```dart
Future<String?> _obnovNativni()
```

**Účel:** Dodá startu a návratu do popředí id pásma z Androidu bez rizika výjimky.

**Vstupy:** Injektovaný _nactiNativni (produkčně nactiNativniPasmo, v testovacím konstruktoru volitelně null).

**Výstup:** id nebo null (bez závislosti, null odpověď, výjimka).

**Postup:** Bez závislosti vrátí null; jinak await f() a vrátí id; catch vrátí null s logem.

**Vedlejší účinky:** Delegovaná závislost produkčně zapisuje posledniNativniPasmo.

**Chyby a meze:** Fail-open: chyba Androidu znamená pokračovat jen otiskem offsetů.

**Volající a závislosti:** syncAtStartup, syncOnResume.

**Čas a souběh:** Asynchronní; v syncOnResume běží ještě před nastavením času poslední kontroly.

**Příklady:** `TZU-12`, `TZU-14` v [tabulce scénářů](#priklady).

<a id="symbol-ba4964fb46e01b89"></a>
## TimezoneSyncService.detectedTimeZone

ID `SYMBOL-ba4964fb46e01b89`; zdrojový rozsah 402–404.

```dart
String? get detectedTimeZone
```

**Účel:** Zpřístupní poslední výsledek lokální detekce.

**Vstupy:** Žádné explicitní parametry; _detected v této instanci.

**Výstup:** String?; null před init nebo po neúspěšné detekci při návratu.

**Postup:** Vrátí pole bez nové detekce a bez dotazu na profil.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Není to serverem právě potvrzená zóna ani důkaz úspěšného syncu.

**Volající a závislosti:** Diagnostický/testovací veřejný getter; produkční lib volání nenalezeno mimo deklaraci.

**Čas a souběh:** Synchronní snapshot pole; async odpověď _sync sama toto pole nepřepisuje.

**Příklady:** Význam se kontroluje v odpovídajícím startovním/synchronizačním průchodu a po samostatném přečtení delegace; vlastní runtime příklad se zde netvrdí.

<a id="symbol-cb191cf4a151a231"></a>
## TimezoneSyncService.cekajiciZmena

ID `SYMBOL-cb191cf4a151a231`; zdrojový rozsah 412–413.

```dart
static final ValueNotifier<ZmenaPasma?> cekajiciZmena
```

**Účel:** Předá hlavnímu rámci, že je co ukázat, bez přímé vazby služby na UI.

**Vstupy:** Zapisují nactiCekajiciZmenu, _zaznamenejZmenu, potvrdUpozorneni, _zrusCekajici a návratová větev _sync.

**Výstup:** ZmenaPasma nebo null.

**Postup:** ValueNotifier: posluchače vyvolá jen změna hodnoty podle ZmenaPasma.==.

**Vedlejší účinky:** Synchronní vyvolání posluchačů, produkčně MainScaffold._onZmenaPasma.

**Chyby a meze:** Statický, tedy společný všem instancím služby a nezávislý na účtu; vymazání hodnoty nezavře již otevřený dialog.

**Volající a závislosti:** MainScaffold (addListener/removeListener, čtení value); služba.

**Čas a souběh:** Synchronní notifikace v isolátu UI; přežije overrideInstance.

**Příklady:** `TZU-01`, `TZU-04`, `TZU-20` v [tabulce scénářů](#priklady).

<a id="symbol-8cdbe05285b9da96"></a>
## TimezoneSyncService.nactiCekajiciZmenu

ID `SYMBOL-8cdbe05285b9da96`; zdrojový rozsah 417–437.

```dart
Future<ZmenaPasma?> nactiCekajiciZmenu()
```

**Účel:** Zobrazí upozornění i tehdy, když byla aplikace mezi zjištěním změny a dialogem zabitá. Uložené upozornění, které se týká jen jiného názvu pásma se stejným posunem, smaže.

**Vstupy:** SharedPreferences tz_zmena_cekajici_z a tz_zmena_cekajici_na; _now() pro shodu posunu a pro posun.

**Výstup:** ZmenaPasma nebo null (některý klíč chybí či je prázdný; pásma mají stejný posun; chyba).

**Postup:** Přečte oba klíče; chybí-li některý nebo je prázdný, vrátí null. Vrátí-li pasmaSeStejnymPosunem(z, na, _now()) true, zavolá _zrusCekajici (smaže oba klíče a vynuluje signál) a vrátí null. Jinak vytvoří ZmenaPasma s posunem pro aktuální okamžik, nastaví cekajiciZmena a vrátí ji.

**Vedlejší účinky:** Při stejném posunu maže oba čekající klíče a nuluje cekajiciZmena; jinak nastaví cekajiciZmena (může vyvolat dialog). pasmaSeStejnymPosunem a posunPasemMinut už načtenou databázi pásem znovu nenačítají, takže tz.local nemění (K-R5V-1). Log při chybě.

**Chyby a meze:** Nikdy nehází. Chybějící klíč hodnotu signálu nenuluje: dříve nastavená hodnota zůstává. Shoda posunu se počítá k datu načtení: upozornění uložené v týdnu odlišného letního času se může později smazat.

**Volající a závislosti:** Post-frame callback MainScaffold.initState; potom MainScaffold._onZmenaPasma.

**Čas a souběh:** Asynchronní; shoda i posun se přepočítají podle data načtení, ne podle data zjištění změny.

**Příklady:** `TZU-03`, `TZU-05`, `TZU-18`, `TZU-21` v [tabulce scénářů](#priklady).

<a id="symbol-5eee38b16c4fffa9"></a>
## TimezoneSyncService.potvrdUpozorneni

ID `SYMBOL-5eee38b16c4fffa9`; zdrojový rozsah 442–457.

```dart
Future<void> potvrdUpozorneni()
```

**Účel:** Zajistí, že se stejná potvrzená změna neukáže znovu.

**Vstupy:** Aktuální cekajiciZmena.value.na, jinak uložený tz_zmena_cekajici_na.

**Výstup:** void.

**Postup:** Vezme na ze signálu a hned signál nastaví na null. Potvrzené pásmo = na ze signálu, jinak z preferencí; neprázdné uloží do tz_zmena_potvrzeno_na. Poté smaže oba čekající klíče.

**Vedlejší účinky:** Nulování signálu, až tři zápisy SharedPreferences, log při chybě. Nemění profil, poměry ICR/ISF ani nastavení dávky.

**Chyby a meze:** Nikdy nehází. Potvrdí cíl, který je v signálu v okamžiku klepnutí, i když se mezitím změnil proti obsahu zobrazeného dialogu (nález FIND-D3-853).

**Volající a závislosti:** ukazUpozorneniNaZmenuPasma po návratu true, předané z MainScaffold._onZmenaPasma.

**Čas a souběh:** Asynchronní; bool výsledky setterů se nečtou.

**Příklady:** `TZU-02`, `TZU-04` v [tabulce scénářů](#priklady).

<a id="symbol-bf3db95a6cf7a306"></a>
## TimezoneSyncService._zrusCekajici

ID `SYMBOL-bf3db95a6cf7a306`; zdrojový rozsah 461–472.

```dart
Future<void> _zrusCekajici(SharedPreferences prefs)
```

**Účel:** Zruší čekající upozornění na změnu pásma, když pásmo telefonu počítá stejně jako pásmo, podle kterého počítá server.

**Vstupy:** prefs: instance SharedPreferences od volajícího; klíče tz_zmena_cekajici_z a tz_zmena_cekajici_na.

**Výstup:** `Future<void>`.

**Postup:** Je-li některý z obou čekajících klíčů přítomný (není null), smaže tz_zmena_cekajici_z a tz_zmena_cekajici_na. Potom vždy nastaví cekajiciZmena na null. Výjimku zachytí a zaloguje.

**Vedlejší účinky:** Až dvě mazání preferencí a nulování statického signálu; posluchače se vyvolají jen při změně hodnoty. tz_zmena_potvrzeno_na, profile_timezone_synced, profil, poměry ICR/ISF ani nastavení dávky nemění. Už otevřený dialog nezavře.

**Chyby a meze:** Nikdy nehází. Prázdný řetězec v klíči je přítomný, a proto se smaže. Selže-li mazání, signál zůstane, protože catch přeskočí nulování. Klíče jsou instalační, ne podle účtu (FIND-D3-856 beze změny).

**Volající a závislosti:** nactiCekajiciZmenu (uložené odkud → kam se stejným posunem) a _sync (větev stejného posunu, před kontrolou přihlášení a před PUT).

**Čas a souběh:** Asynchronní; bool výsledky remove se nečtou. Je-li dialog otevřený, jeho „Rozumím“ po zrušení nic neuloží: signál ani klíč už cíl nemají.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `prefs` | `SharedPreferences` | required | Instance načtená volajícím. |

**Příklady:** `TZU-17`, `TZU-18`, `TZU-20` v [tabulce scénářů](#priklady).

<a id="symbol-d78fb8adfd5f78b3"></a>
## TimezoneSyncService._zaznamenejZmenu

ID `SYMBOL-d78fb8adfd5f78b3`; zdrojový rozsah 476–503.

```dart
Future<void> _zaznamenejZmenu(SharedPreferences prefs, String z, String na)
```

**Účel:** Zaznamená změnu pásma telefonu proti pásmu, podle kterého server dosud počítá.

**Vstupy:** prefs; z = naposledy potvrzené pásmo; na = nově detekované pásmo; tz_zmena_potvrzeno_na a čekající klíče; _now().

**Výstup:** void.

**Postup:** (1) Je-li potvrzené pásmo rovno na a nic nečeká, skončí. (2) Čeká-li přesně z → na, jen doplní signál, pokud je prázdný. (3) Jinak zapíše oba čekající klíče, nastaví signál na novou ZmenaPasma s posunem pro teď a zaloguje.

**Vedlejší účinky:** Až dva zápisy preferencí, nastavení signálu (synchronně může otevřít dialog), log.

**Chyby a meze:** Nikdy nehází (catch s logem). Potlačení podle potvrzeného pásma porovnává jen cíl: dříve potvrzené stejné cílové pásmo bez čekající položky změnu neohlásí.

**Volající a závislosti:** _sync, když existuje neprázdné potvrzené pásmo různé od detekovaného; volá se před kontrolou přihlášení a před PUT.

**Čas a souběh:** Asynchronní; souběžné pokusy mohou zapsat totéž, poslední zápis vyhrává.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `prefs` | `SharedPreferences` | required | Instance načtená v _sync. |
| `z` | `String` | required | Pásmo potvrzené serverem. |
| `na` | `String` | required | Nové detekované pásmo. |

**Příklady:** `TZU-01`, `TZU-06`, `TZU-09` v [tabulce scénářů](#priklady).

<a id="symbol-94ab1bc73110697d"></a>
## TimezoneSyncService.initAtStartup

ID `SYMBOL-94ab1bc73110697d`; zdrojový rozsah 505–509.

```dart
void initAtStartup()
```

**Účel:** Detekuje místní zónu před plánováním notifikací.

**Vstupy:** Žádné explicitní parametry; injektovaný _detect.

**Výstup:** void, uloží návrat do _detected.

**Postup:** Jediné přiřazení _detected=_detect().

**Vedlejší účinky:** Produkční detektor mění tz.local; žádné HTTP, auth nebo prefs potvrzení.

**Chyby a meze:** Metoda nemá try/catch. Injektovaný throwing detector chybu propaguje; produkční detektor vlastní chyby běžně převádí na null.

**Volající a závislosti:** main._initLocalTimeZone před configureDependencies a plánovací inicializací.

**Čas a souběh:** Synchronní; neplní _lastResumeCheck, takže první resumed není startupem throttlován.

**Příklady:** `TZ17-10` v [tabulce scénářů](#priklady).

<a id="symbol-2af99932efd951dd"></a>
## TimezoneSyncService.syncAtStartup

ID `SYMBOL-2af99932efd951dd`; zdrojový rozsah 511–522.

```dart
Future<TimezoneSyncOutcome> syncAtStartup()
```

**Účel:** Po nalezení přihlášení při startu načte pásmo z Androidu, případně znovu detekuje a zkusí poslat zónu.

**Vstupy:** Žádné explicitní parametry; _obnovNativni, _detect a _detected uložená initAtStartup.

**Výstup:** `Future<TimezoneSyncOutcome>` vrácená _sync.

**Postup:** await _obnovNativni(). Pokud vrátí id, uloží je do _posledniNativniId a nastaví _detected = _detect() ?? _detected (nový neúspěch nepřepíše starou hodnotu). Potom _sync(_detected).

**Vedlejší účinky:** Platformní dotaz, případná nová detekce s tz.local a vedlejší účinky _sync včetně upozornění na změnu.

**Chyby a meze:** Bez předchozí i nové detekce vrátí detectionFailed. Nemá vlastní throttle, časový limit ani lokální catch; _obnovNativni nehází.

**Volající a závislosti:** main._syncTimezoneToProfile z auth čekací microtasky po token!=null.

**Čas a souběh:** Asynchronní; startup a resume mohou souběžně provádět _sync.

**Příklady:** `TZ17-11`, `TZU-12` v [tabulce scénářů](#priklady).

<a id="symbol-6c760e7fba606090"></a>
## TimezoneSyncService.syncOnResume

ID `SYMBOL-6c760e7fba606090`; zdrojový rozsah 524–555.

```dart
Future<TimezoneSyncOutcome> syncOnResume()
```

**Účel:** Při návratu do popředí načte pásmo z Androidu, časově omezí novou detekci (kromě změny id Androidu) a zkusí potvrzení profilu.

**Vstupy:** Žádné explicitní parametry; _now, _lastResumeCheck, interval, _obnovNativni, _posledniNativniId a _detect.

**Výstup:** `Future<TimezoneSyncOutcome>`; throttled nebo výsledek _sync, při výjimce failed.

**Postup:** Získá now a last. await _obnovNativni(); změna = nové id a předchozí id existují a liší se; nové id uloží. Bez změny id a při last!=null a now-last<interval vrátí throttled. Jinak uloží now, detekuje fresh, při změně loguje, uloží i null do _detected a čeká _sync(fresh).

**Vedlejší účinky:** Platformní dotaz při každém návratu (i throttled), paměť, produkčně tz.local a případně prefs/upozornění/profil/log.

**Chyby a meze:** Neúspěch neresetuje poslední kontrolu. Záporný rozdíl po vrácení hodin splňuje throttle. Neexistuje automatický retry po uplynutí intervalu. První návrat po startu bez načteného id změnu id nepozná a řídí se jen intervalem.

**Volající a závislosti:** MainScaffold.didChangeAppLifecycleState(resumed) přes unawaited; catch je uvnitř této metody.

**Čas a souběh:** Hranice přesně 5 min již pustí. Čas kontroly se ukládá až po prvním await (dotaz na Android), takže dva rychle po sobě jdoucí návraty mohou brzdou projít oba; startup _sync zámek nesdílí.

**Příklady:** `TZ17-12`, `TZ17-13`, `TZ17-14`, `TZ17-15`, `TZ17-16`, `TZU-13`, `TZU-14` v [tabulce scénářů](#priklady).

<a id="symbol-25e46cc5e8de015a"></a>
## TimezoneSyncService._sync

ID `SYMBOL-25e46cc5e8de015a`; zdrojový rozsah 557–619.

```dart
Future<TimezoneSyncOutcome> _sync(String? tzName)
```

**Účel:** Přenese neprázdný návrh názvu zóny do profilu a zrcadla potvrzené zóny. Při odlišném posunu od potvrzené zóny zaznamená upozornění na změnu; při stejném posunu je jen zruší.

**Vstupy:** tzName:String?; SharedPreferences profile_timezone_synced, cgm_libre_tz, klíče upozornění, _now(), auth a aktualizační callback.

**Výstup:** Future šesti výsledků bez throttled: detectionFailed/unchanged/notAuthenticated/sent/notConfirmed/failed.

**Postup:** Null či empty vrátí detectionFailed před prefs. Načte prefs a alreadySynced, neprázdnou cache zrcadlí do cgm_libre_tz. Při rovnosti cache s tzName smaže čekající upozornění na jiné pásmo (telefon je zpět v pásmu serveru) a vrátí unchanged před auth. Jinak při neprázdné cache: vrátí-li pasmaSeStejnymPosunem(cache, tzName, _now()) true, zavolá _zrusCekajici (smaže i čekající upozornění na jiné pásmo a vynuluje signál) a upozornění nezakládá; jinak zavolá _zaznamenejZmenu(cache, tzName). Obojí ještě před auth; úplně první sync bez cache upozornění nezakládá. Bez auth vrátí notAuthenticated. Jinak PUT{timezone:tzName}, i ve větvi stejného posunu; odpověď timezone castuje String?, neprázdnou hodnotu zrcadlí i při odlišnosti. Jen přesná rovnost zapíše profile_timezone_synced a vrátí sent, ostatní notConfirmed.

**Vedlejší účinky:** Více samostatných prefs zápisů a mazání, signál cekajiciZmena (synchronně může otevřít dialog před PUT, nebo jej vynulovat) a jeden PUT. Výpočet shody a posunu už načtenou databázi pásem znovu nenačítá, takže tz.local nemění (K-R5V-1). Do profilu jde jen timezone; poměry ani nastavení dávky se nemění. Předčasné zápisy se při pozdější chybě nevrací.

**Chyby a meze:** Každá zachycená chyba/cast→failed. Upozornění vzniká i offline, bez přihlášení a při notConfirmed, kdy server pásmo ještě nepřevzal. Změna jen názvu se stejným posunem ve třech sondách projde bez upozornění, i když se pravidla mohou lišit dnem přechodu letního času (FIND-D3-934). Cache shoda není aktuální čtení serveru. Chybí účetní generace/mutex.

**Volající a závislosti:** syncAtStartup(_detected) a syncOnResume(fresh).

**Čas a souběh:** Sekvenční awaits bez transakce napříč klientem/serverem/prefs a bez vlastního timeoutu nebo retry. Přepnutí účtu maže cgm_libre_tz, ale ne profile_timezone_synced ani klíče upozornění.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `tzName` | `String?` | required nullable | Navrhované jméno zóny; null/empty bez requestu. |

**Příklady:** `TZ17-17`, `TZ17-18`, `TZ17-19`, `TZ17-20`, `TZ17-21`, `TZ17-22`, `TZ17-23`, `TZ17-24`, `TZ17-25`, `TZ17-26`, `TZU-01`, `TZU-06`, `TZU-07`, `TZU-08`, `TZU-17`, `TZU-19`, `TZU-20` v [tabulce scénářů](#priklady).

<a id="dialog-zmeny-pasma"></a>
## Dialog změny pásma

Zdroj `mobile/lib/presentation/widgets/zmena_pasma_dialog.dart` (nový soubor od revize `7542ac8a`, rada k restartu od `1d4fc0e2`). Dialog jen informuje; tlačítko **Rozumím** předává volajícímu výsledek true, zavření jinou cestou nic nepotvrzuje. Kdy se dialog otevírá, řídí [hlavní rámec](hlavni-ramec.md#symbol-b2e77d58d4836493).

<a id="symbol-50fafe94a97c4b72"></a>
## ZmenaPasmaDialog

ID `SYMBOL-50fafe94a97c4b72`; zdroj `mobile/lib/presentation/widgets/zmena_pasma_dialog.dart`, rozsah 20–71.

```dart
class ZmenaPasmaDialog extends StatelessWidget
```

**Účel:** Sdělí odkud a kam se pásmo změnilo, posun hodin, že den a denní úseky se počítají podle místního času a že ICR a ISF musí člověk případně upravit sám.

**Vstupy:** zmena: ZmenaPasma; lokalizace aplikace; globální hlášení Androidu pro radu k restartu.

**Výstup:** AlertDialog s klíčem tzZmenaDialog a jediným tlačítkem.

**Postup:** Bezstavový widget; obsah skládá build.

**Vedlejší účinky:** Žádné vlastní; tlačítko zavře dialog s výsledkem true.

**Chyby a meze:** Předpokládá dostupné AppLocalizations (operátor !).

**Volající a závislosti:** ukazUpozorneniNaZmenuPasma přes showDialog; widgetový test.

**Čas a souběh:** Synchronní sestavení.

**Příklady:** `TZU-01`, `TZU-11` v [tabulce scénářů](#priklady).

<a id="symbol-56060c18ad96b784"></a>
## ZmenaPasmaDialog.new

ID `SYMBOL-56060c18ad96b784`; zdroj `mobile/lib/presentation/widgets/zmena_pasma_dialog.dart`, rozsah 21–21.

```dart
const ZmenaPasmaDialog({super.key, required this.zmena})
```

**Účel:** Uloží zobrazovanou změnu.

**Vstupy:** key: Key? volitelně; zmena: ZmenaPasma povinně.

**Výstup:** Nová instance widgetu.

**Postup:** Přiřazení.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a závislosti:** Builder v ukazUpozorneniNaZmenuPasma.

**Čas a souběh:** Synchronní.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `key` | `Key?` | null | Klíč widgetu. |
| `zmena` | `ZmenaPasma` | required | Obsah dialogu; během zobrazení se nemění. |

**Příklady:** Význam se kontroluje v průchodu upozornění na změnu pásma a po samostatném přečtení delegace; vlastní runtime příklad se zde netvrdí.

<a id="symbol-6799234ed687a244"></a>
## ZmenaPasmaDialog.build

ID `SYMBOL-6799234ed687a244`; zdroj `mobile/lib/presentation/widgets/zmena_pasma_dialog.dart`, rozsah 25–70.

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Zobrazí uživateli celou informaci o změně v jazyce aplikace.

**Vstupy:** context s AppLocalizations; zmena; hodinyAplikaceVeStaremPasmu().

**Výstup:** AlertDialog: ikona hodin, titulek tzZmenaTitulek, posuvný obsah a tlačítko tzZmenaRozumim (klíč tzZmenaRozumim).

**Postup:** Řádek tzZmenaPasma(z, na); při nenulovém posunu řádek tzZmenaPosun(formatujPosunPasma); text tzZmenaDenniUseky; tučný tzZmenaPomery; pokud Android hlásí jiný posun než Dart, text run5TzRestartHint (klíč tzZmenaRestart).

**Vedlejší účinky:** Žádné; čte globální hlášení Androidu.

**Chyby a meze:** IANA názvy se zobrazují tak, jak jsou (například America/New_York), bez překladu na město. Rada k restartu se vyhodnocuje při každém sestavení, ne jednou při otevření.

**Volající a závislosti:** Flutter při zobrazení a přestavbě dialogu.

**Čas a souběh:** Synchronní.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `context` | `BuildContext` | required | Kontext dialogu s lokalizací. |

**Příklady:** `TZU-01`, `TZU-10`, `TZU-11` v [tabulce scénářů](#priklady).

<a id="symbol-0c4f5ca113bf7b2f"></a>
## ZmenaPasmaDialog.build.@onPressed:1

ID `SYMBOL-0c4f5ca113bf7b2f`; zdroj `mobile/lib/presentation/widgets/zmena_pasma_dialog.dart`, rozsah 65–65.

```dart
() => Navigator.of(context).pop(true)
```

**Účel:** Odliší výslovné potvrzení od zavření jinou cestou.

**Vstupy:** context dialogu.

**Výstup:** void; showDialog vrátí true.

**Postup:** Navigator.of(context).pop(true).

**Vedlejší účinky:** Zavře trasu dialogu; potvrzení zapisuje až volající.

**Chyby a meze:** Žádné vlastní.

**Volající a závislosti:** FilledButton tzZmenaRozumim.

**Čas a souběh:** Synchronní.

**Příklady:** `TZU-02` v [tabulce scénářů](#priklady).

<a id="symbol-a54501f59e3162e8"></a>
## ukazUpozorneniNaZmenuPasma

ID `SYMBOL-a54501f59e3162e8`; zdroj `mobile/lib/presentation/widgets/zmena_pasma_dialog.dart`, rozsah 75–85.

```dart
Future<void> ukazUpozorneniNaZmenuPasma(BuildContext context, ZmenaPasma zmena, {required Future<void> Function() potvrd})
```

**Účel:** Spojí zobrazení dialogu se zápisem potvrzení, aby zavření bez tlačítka nic nepotvrdilo.

**Vstupy:** context; zmena; potvrd: async callback.

**Výstup:** Future\<void> dokončený po zavření dialogu a případném potvrzení.

**Postup:** await showDialog\<bool> s builderem ZmenaPasmaDialog; jen při výsledku true await potvrd().

**Vedlejší účinky:** Otevře modální dialog (výchozí kořenový navigátor, zavíratelný klepnutím mimo a systémovým Zpět); při true delegované zápisy potvrzení.

**Chyby a meze:** Vlastní catch nemá; chyby zachytí volající _onZmenaPasma. Zavření Zpět nebo klepnutím mimo vrací null a nepotvrzuje.

**Volající a závislosti:** MainScaffold._onZmenaPasma.

**Čas a souběh:** Asynchronní; neřeší souběh dvou dialogů, to hlídá volající.

| Parametr | Typ | Povinnost / výchozí hodnota | Význam |
|---|---|---|---|
| `context` | `BuildContext` | required | Kontext hlavního rámce. |
| `zmena` | `ZmenaPasma` | required | Zobrazovaná změna. |
| `potvrd` | `Future<void> Function()` | required | Zápis potvrzení; produkčně TimezoneSyncService.instance.potvrdUpozorneni. |

**Příklady:** `TZU-02`, `TZU-03` v [tabulce scénářů](#priklady).

<a id="symbol-153d3e9dab6b4e08"></a>
## ukazUpozorneniNaZmenuPasma.@builder:1

ID `SYMBOL-153d3e9dab6b4e08`; zdroj `mobile/lib/presentation/widgets/zmena_pasma_dialog.dart`, rozsah 82–82.

```dart
(_) => ZmenaPasmaDialog(zmena: zmena)
```

**Účel:** Vytvoří obsah dialogu pro showDialog.

**Vstupy:** Ignorovaný kontext builderu; zachycená zmena.

**Výstup:** ZmenaPasmaDialog.

**Postup:** Konstrukce widgetu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a závislosti:** showDialog.

**Čas a souběh:** Synchronní.

**Příklady:** Význam se kontroluje v průchodu upozornění na změnu pásma a po samostatném přečtení delegace; vlastní runtime příklad se zde netvrdí.

## Stav, klíče a vlastnictví

| Pole / klíč | Typ | Výchozí stav nebo hodnota | Význam a použití | Jednotka |
|---|---|---|---|---|
| `kProfileTimezoneSyncedKey` | `String const` | profile_timezone_synced | Instalační prefs klíč poslední přesné potvrzené odpovědi; není per-user. _sync čte, přesná shoda odpovědi zapisuje; neplní se při notConfirmed. | Bez fyzikální jednotky; klíč pro IANA název zóny. |
| `PrefKeys.cgmLibreTimezone` | `String key` | cgm_libre_tz | Zrcadlo poslední neprázdné serverové/uložené odpovědi pro naivní Abbott čas. _sync zapíše i staroucache před auth nebo odlišnou odpověď; spotřebují foreground/backgroundLLU parsery; cleanup jej maže. | Bez fyzikální jednotky; klíč pro IANA název zóny. |
| `_instance` | `TimezoneSyncService?` | null | Sdílená reference v isolátu. instance lazy zapisuje, overrideInstance nahrazuje, žádné rušení starýchFutures. | Reference objektu, bez fyzikální jednotky. |
| `_detect` | `String? Function()` | required callback | Lokální detektor. initAtStartup, syncAtStartup (po úspěšném dotazu na Android) a syncOnResume jej synchronně volají; produkční callback čte globální posledniNativniPasmo a může měnit tz.local. | Callback vrací nullable název IANA zóny, bez fyzikální jednotky. |
| `_updateProfile` | `Future<Map<String,dynamic>> Function(Map<String,dynamic>)` | required callback | Delegace PUT profilu. _sync po auth odesílá pouze timezone. | Callback přijímá a vrací mapu; timezone je název zóny, bez fyzikální jednotky. |
| `_isAuthenticated` | `Future<bool> Function()` | required callback | Předběžná přítomnost tokenu. _sync jej nevolá při cache shodě. | Callback vrací bool, bez fyzikální jednotky. |
| `_now` | `DateTime Function()` | DateTime.now tear-off | Hodiny pro throttle v syncOnResume a okamžik pro posun a shodu pásem v nactiCekajiciZmenu, _zaznamenejZmenu a _sync; nepřepíná systémové hodiny. | Callback vrací DateTime, tedy časový okamžik; jeho lokální reprezentace není interval. |
| `resumeCheckInterval` | `Duration` | 5min | Minimální odstup kontrol při resumed; bez validace. Čte syncOnResume, final instance field. | Časový interval Duration; výchozí hodnota je 5 minut. |
| `_detected` | `String?` | null | Poslední detekce, nikoli potvrzený serverový údaj. initAtStartup a syncOnResume zapisují včetně null; detectedTimeZone a syncAtStartup čtou, syncOnResume čte starou hodnotu pro log změny. | Nullable IANA název zóny, bez fyzikální jednotky. |
| `_lastResumeCheck` | `DateTime?` | null | Čas poslední povolené kontroly, ne úspěšného PUT. syncOnResume jej čte na začátku a zapisuje až po dotazu na Android, před detekcí; startup jej neplní, chyba nevrací. | Nullable časový okamžik DateTime poslední povolené kontroly. |
| `_nactiNativni` | `Future<NativniPasmo?> Function()?` | null; produkčně nactiNativniPasmo | Dotaz na pásmo z Androidu. Volá jen _obnovNativni; null vypne nativní cestu. | Callback vrací nullable záznam pásma; posun v minutách. |
| `_posledniNativniId` | `String?` | null | Id z Androidu při poslední kontrole. Zapisují syncAtStartup a syncOnResume; změna proti této hodnotě přeskočí pětiminutovou brzdu. | Nullable IANA název, bez fyzikální jednotky. |
| `posledniNativniPasmo` | `NativniPasmo?` globální | null | Poslední úspěšné hlášení Androidu pro detekci a radu k restartu; neúspěch jej nemaže. | Záznam s IANA id a posunem v minutách. |
| `cekajiciZmena` | `ValueNotifier<ZmenaPasma?>` statický | null | Signál čekajícího upozornění pro hlavní rámec; [karta](#symbol-cb191cf4a151a231). | Bez fyzikální jednotky. |
| `tz_zmena_cekajici_z`, `tz_zmena_cekajici_na` | SharedPreferences String | chybí | Čekající upozornění odkud/kam; přežije restart. Zapisuje _zaznamenejZmenu, maže potvrdUpozorneni, návratová větev _sync a _zrusCekajici (stejný posun při načtení i v _sync); úklid účtu je nemaže. | IANA názvy, bez fyzikální jednotky. |
| `tz_zmena_potvrzeno_na` | SharedPreferences String | chybí | Cílové pásmo posledního „Rozumím“; nikdy se nemaže, není podle účtu. | IANA název, bez fyzikální jednotky. |

<a id="priklady"></a>
## Příklady

Každý scénář má ručně odvozené očekávání. Jde o syntetické vstupy a pořadí větví, nikoli provedený test či pozorování telefonu.

| ID | Syntetická situace | Nezávislé očekávání |
|---|---|---|
| `TZ17-01` | Všechny tři offsety odpovídají Praze i dalším kandidátům. | Europe/Prague vyhraje pořadím preference; nejde o důkaz polohy. |
| `TZ17-02` | Úspěšná inicializace, shodný pražský otisk, setLocal=false. | Název je vrácen. Byla-li databáze dosud prázdná (první načtení v procesu), je tz.local po initializeDatabase UTC; při už načtené databázi se nemění. |
| `TZ17-03` | Žádná zóna nesplní všechny sondy; setLocal=true. | Vrátí null a výslovně nastaví místní knihovní UTC. |
| `TZ17-04` | Inicializace hodí před dokončením. | Outer catch vrátí null; závěrečný výslovný fallback není zaručen. |
| `TZ17-05` | Sonda now je UTC DateTime, OS má jiný místní offset. | Callback pro tuto sondu vrátí Duration.zero. |
| `TZ17-06` | První sonda shodná, druhá má jiný offset. | matchesDevice vrátí false a třetí kandidátní datum již netvoří. |
| `TZ17-07` | Konstruktor dostane callbacky s počítadly volání. | Vznikne objekt; callbacky se konstrukcí nevyvolají. |
| `TZ17-08` | Dva přístupy k instance bez mezilehlého override. | Vrátí stejný odkaz; samotný getter nic nesynchronizuje. |
| `TZ17-09` | Starý objekt čeká na odpověď PUT; zavolá se overrideInstance(null). | Starý Future pokračuje; další getter vytvoří novou instanci. |
| `TZ17-10` | Injektovaný detect při initAtStartup přímo hodí. | Výjimka se propaguje; initAtStartup nemá vlastní catch. |
| `TZ17-11` | syncAtStartup před jakoukoli init, _detected=null. | detectionFailed bez čtení prefs nebo PUT. |
| `TZ17-12` | První resumed po startu, last je null. | Kontrola je dovolená nezávisle na čase startovní detekce. |
| `TZ17-13` | Od předchozí kontroly uplynulo 4 min 59,999 s; default 5 min. | throttled bez nové detekce. |
| `TZ17-14` | Od kontroly uplynulo přesně 5 min. | Brzda kontrolu propustí; další stav určí detekce a _sync. |
| `TZ17-15` | Po vrácení hodin je now−last = −1 min. | throttled, protože záporný rozdíl je menší než interval. |
| `TZ17-16` | Pokus skončil failed; další resumed přišel po 1 min. | throttled; chyba čas poslední kontroly nemaže. |
| `TZ17-17` | tzName je null nebo prázdný řetězec. | detectionFailed před prefs; profil se tím nepřepíná na Prahu. |
| `TZ17-18` | Návrh i cache jsou Europe/Prague; auth callback by vrátil false. | Nejprve zrcadlení do cgm_libre_tz, pak unchanged; auth se nevolá. |
| `TZ17-19` | Cache Prague, nový návrh London, auth=false. | Zrcadlí starou Prague, potom notAuthenticated bez PUT. |
| `TZ17-20` | Server přesně potvrdí novou London; prefs settery vracejí false bez výjimky. | sent; bool návraty se ignorují, trvalý diskový zápis se tím neprokazuje. |
| `TZ17-21` | Návrh London, server vrátí neprázdnou Prague. | Libre zrcadlo je Prague; potvrzovací cache se nepřepíše; notConfirmed. |
| `TZ17-22` | Odpověď nemá timezone nebo obsahuje null. | notConfirmed; potvrzovací cache se nepřepisuje. |
| `TZ17-23` | Odpověď timezone obsahuje číslo. | Cast na String? selže a vrátí failed; starší místní účinky zůstávají. |
| `TZ17-24` | PUT uspěl, pozdější prefs setter hodí. | failed může následovat po skutečném serverovém zápisu; rollback zde není. |
| `TZ17-25` | Po změně účtu zůstala stará potvrzovací cache, Libre zrcadlo se smazalo a cache odpovídá zařízení. | Pokus ji může znovu zrcadlit a vrátit unchanged bez ověření nového profilu. |
| `TZ17-26` | Startup a dovolený resumed vstoupí do _sync před dokončením prvního PUT. | Chybí společný mutex; oba mohou použít předchozí cache a odeslat PUT. |
| `TZU-01` | Přílet Praha → New York 15. 1. 2027; Android hlásí America/New_York, offset −300 min; návrat do popředí. | Předchozí kontrola za běhu aplikace hlásila Europe/Prague, id z Androidu se tedy změnilo a brzda se přeskočí (po novém spuštění vede stejnou cestou syncAtStartup). Detekce vrátí America/New_York. _sync zapíše čekající Europe/Prague → America/New_York a nastaví signál s posunem −360 min; dialog se otevře ještě před PUT. Řádky: „Telefon je teď v časovém pásmu America/New_York (dřív Europe/Prague).“, „Posun hodin: -6 h“, věta o dni a úsecích dne a tučná věta o ICR/ISF. PUT {timezone: America/New_York} vrátí totéž ⇒ sent; čekající upozornění zůstává do „Rozumím“. |
| `TZU-02` | Po TZU-01 klepne uživatel na „Rozumím“. | Signál null, tz_zmena_potvrzeno_na = America/New_York, čekající klíče smazány. Další návrat: cache = detekce ⇒ unchanged, dialog se neukáže. Profil, ICR, ISF ani nastavení dávky se nezměnily. |
| `TZU-03` | Po TZU-01 uživatel dialog zavře systémovým Zpět nebo klepnutím mimo něj. | showDialog vrátí null, potvrzení se nevolá; klíče i signál zůstávají. Při dalším návratu do popředí _onZmenaPasma dialog nabídne znovu; po zabití aplikace jej obnoví post-frame načtení. Tlačítko pro „odmítnout“ dialog nemá. |
| `TZU-04` | Dialog Europe/Prague → America/New_York je otevřený; aplikace v pozadí, telefon se přepne na America/Chicago, server NY už potvrdil; návrat. | Nové čekající America/New_York → America/Chicago přepíše klíče i signál, druhý dialog se neotevře (guard). Klepnutí „Rozumím“ v původním dialogu potvrdí America/Chicago a smaže čekající; upozornění na Chicago se už neukáže, ačkoli uživatel viděl text o New Yorku (nález FIND-D3-853). |
| `TZU-05` | Telefon zůstává v Praze; 28. 3. 2027 přechod na letní čas. | IANA název se nemění (Android i otisk dávají Europe/Prague) ⇒ cache = detekce ⇒ unchanged, žádné upozornění. Změna letního času není změnou pásma. U čekajícího upozornění Praha → New York načteného v týdnu, kdy Evropa a USA mají různý režim, vyjde posun jiný (např. −5 h mezi koncem letního času v Evropě 25. 10. a v USA 1. 11. 2026), protože se počítá pro okamžik načtení. |
| `TZU-06` | TZU-01 bez sítě (PUT selže, cache zůstává Europe/Prague); uživatel nic nepotvrdí a telefon se vrátí do Europe/Prague. | _sync: cache = detekce, čeká se na jiné pásmo ⇒ čekající klíče smazány, signál null, unchanged. Případně otevřený dialog se tím nezavře; „Rozumím“ pak nic neuloží (potvrzované pásmo je null). |
| `TZU-07` | Úplně první synchronizace na nové instalaci (profile_timezone_synced chybí), telefon v America/New_York. | Žádné upozornění: první sync se za změnu nepovažuje. Proběhne PUT a po potvrzení se uloží cache. |
| `TZU-08` | Přílet do New Yorku bez přihlášení nebo offline. | Upozornění se zaznamená ještě před kontrolou přihlášení; výsledek notAuthenticated nebo failed. Dialog se ukáže, jakmile je hlavní rámec zobrazený, i když server pásmo ještě nepřevzal (nález FIND-D3-854). Další pokus o PUT přijde až s dalším startem nebo dovoleným návratem. |
| `TZU-09` | Po TZU-02 návrat domů America/New_York → Europe/Prague. | Potvrzené pásmo (New York) se nerovná novému cíli ⇒ nové upozornění America/New_York → Europe/Prague s posunem „+6 h“. |
| `TZU-10` | Formát posunu a neznámé pásmo. | formatujPosunPasma: −360 → „-6 h“, 330 → „+5:30 h“, −570 → „-9:30 h“, 0 → „0 h“. Pokud databáze timezone některý název nezná, posunPasemMinut vrátí null a dialog řádek „Posun hodin“ vynechá. |
| `TZU-11` | Po změně pásma za běhu Android hlásí −300 min, Dart dál používá +60 min. | hodinyAplikaceVeStaremPasmu() = true ⇒ dialog připojí větu, že se časy v aplikaci srovnají až po novém spuštění a alarmy glykémie běží dál. Po novém spuštění se offsety shodují a věta zmizí (projektové tvrzení o chování Dartu nebylo ověřeno na zařízení). |
| `TZU-12` | iOS, test nebo build bez metody timeZoneId. | nactiNativniPasmo vrátí null, posledniNativniPasmo zůstane null; detekce jen otiskem (pro New York může vyjít America/Detroit), brzda 5 min bez výjimky, věta o restartu se nikdy nezobrazí. |
| `TZU-13` | Návrat 1 min po poslední kontrole; id z Androidu se od minulé kontroly změnilo. | Brzda se přeskočí, proběhne detekce a _sync. Bez změny id by výsledek byl throttled. |
| `TZU-14` | Dva návraty do popředí během zlomku sekundy, poslední kontrola starší než 5 min. | Oba čekají na dotaz Androidu dřív, než se uloží čas kontroly ⇒ oba mohou projít brzdou a spustit _sync se dvěma PUT (nález FIND-D3-857). Druhý zápis upozornění najde stejnou čekající změnu a jen doplní signál. |
| `TZU-15` | Účet A má čekající Europe/Prague → America/New_York; odhlášení a přihlášení účtu B na stejném telefonu. | Klíče upozornění ani potvrzovací cache nejsou v úklidu účtu ⇒ po zobrazení hlavního rámce se účtu B ukáže upozornění účtu A (nález FIND-D3-856, souvisí s FIND-D3-851). |
| `TZU-16` | GET /api/v1/wearables/daily?days=3, profil America/New_York, okamžik 2027-01-15T03:00Z (v New Yorku 14. 1. 22:00). | to_date 2027-01-14, from_date 2027-01-12; okno přehledu zdrojů 2027-01-12T00:00−05:00 až 2027-01-15T00:00−05:00, tz_name America/New_York. Starší revize používala pražské půlnoci (00:00+01:00) a tz_name Europe/Prague. Profil bez pásma ⇒ výchozí Europe/Prague, okno beze změny. |
| `TZU-17` | Telefon nastavený na Europe/Bratislava má z doby otisku potvrzené Europe/Prague. Po aktualizaci Android hlásí Europe/Bratislava; návrat do popředí 15. 1. 2027. | Detekce vrátí Europe/Bratislava ≠ cache. pasmaSeStejnymPosunem(Europe/Prague, Europe/Bratislava) vyjde true (teď a 15. 1. obě +60 min, 15. 7. obě +120 min) ⇒ _zrusCekajici (klíče chybí, signál null); upozornění ani dialog nevznikne. PUT {timezone: Europe/Bratislava} vrátí totéž ⇒ sent, cache = Europe/Bratislava. Ve vydaném APK 1.41.0+55 upozornění ani pásmo z Androidu nejsou. |
| `TZU-18` | Dřívější repozitářová revize (`7542ac8a`/`1d4fc0e2`) uložila čekající Europe/Prague → Europe/Bratislava; po přechodu na revizi `1e4d0536` se aplikace spustí. | Post-frame nactiCekajiciZmenu: oba klíče jsou, posun shodný ⇒ _zrusCekajici smaže oba klíče a vynuluje signál, vrátí null; _onZmenaPasma nic neukáže. Následný _sync s cache Europe/Prague a detekcí Europe/Bratislava jde stejnou větví jako TZU-17. |
| `TZU-19` | Cesta Praha → Vídeň; Android hlásí Europe/Vienna, telefon je bez sítě, token je uložený. | Shodný posun ⇒ bez upozornění, _zrusCekajici. Auth callback vrátí true, PUT selže ⇒ failed; cache zůstane Europe/Prague. Další dovolený pokus jde stejnou tichou větví, dokud server Europe/Vienna nepřevezme. |
| `TZU-20` | Čeká Europe/Prague → America/New_York (server NY nepřevzal, cache Europe/Prague), dialog byl zavřen tlačítkem Zpět; telefon je potom v Europe/Bratislava. | _sync: cache ≠ detekce, shodný posun Praha × Bratislava ⇒ _zrusCekajici smaže i čekající upozornění na New York a vynuluje signál; při dalším návratu se dialog nenabídne. PUT Europe/Bratislava. Byl-li dialog ještě otevřený, zůstane a „Rozumím“ nic neuloží. |
| `TZU-21` | FIND-D3-934 (pravidla pásem podle IANA tzdata 2026b ověřil nezávislý peer mimo aplikaci; zabalená databáze knihovny 2024a se nedekódovala): cache Europe/Bucharest, Android hlásí Asia/Jerusalem; jednou 15. 6. 2027, podruhé 27. 3. 2027. | 15. 6.: posun obou pásem teď, 15. 1. i 15. 7. je stejný ⇒ bez upozornění, PUT Asia/Jerusalem. 27. 3.: Izrael už má letní čas, Rumunsko ještě ne ⇒ první sonda se liší ⇒ upozornění s posunem „+1 h“. Zůstane-li nepotvrzené a aplikace se znovu spustí po 28. 3., nactiCekajiciZmenu je smaže. V několika dnech kolem přechodů se tak hodiny obou míst liší, aniž by o tom aplikace dala vědět. |
| `TZU-22` | Cache Europe/Prague, Android hlásí Africa/Lagos (bez letního času); 15. 1. 2027. | Teď a 15. 1. obě +60 min, 15. 7. Praha +120 a Lagos +60 ⇒ false ⇒ _zaznamenejZmenu; dialog ukáže „Posun hodin: 0 h“, protože se posun počítá jen pro okamžik zobrazení. Řádek 0 h tak dál existuje, ale jen u pásem, jejichž hodiny se v jinou roční dobu rozejdou. |
| `TZU-23` | Potvrzené nebo nové pásmo databáze timezone nezná (syntetický název Mars/Olympus). | pasmaSeStejnymPosunem zachytí výjimku a vrátí false ⇒ upozornění jako dřív; posunPasemMinut vrátí null a dialog řádek „Posun hodin“ vynechá. |

Scénáře `TZU-17` až `TZU-23` popisují revizi `1e4d0536`; `TZU-21` stojí na pravidlech konkrétních pásem, která nezávislý peer ověřil proti IANA tzdata 2026b mimo aplikaci (zabalená databáze 2024a se nečetla). Scénáře `TZU-…` předpokládají, pokud řádek neuvádí jinak: Android telefon, přihlášený účet, zobrazený hlavní rámec, potvrzené pásmo Europe/Prague, žádné čekající ani potvrzené upozornění a server přesně vracející odeslané pásmo. Data jsou vymyšlená a nic nebylo spuštěno.

[Systémový výklad](../../technika/casove-pasmo-telefon-profil.md) vysvětluje společné hranice profilu, časování a Libre; [upozornění na změnu pásma](../../technika/casove-pasmo-telefon-profil.md#upozorneni-na-zmenu-pasma) má vlastní oddíl.
