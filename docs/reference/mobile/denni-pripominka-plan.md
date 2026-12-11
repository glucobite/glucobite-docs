# Reference mobilu: termíny, obsah a zrušení denní připomínky

[Modulový výklad](../../technika/denni-pripominka-plan.md) · [Postup pro uživatele](../../uzivatel/denni-pripominka-davky.md) · [Doručení smyčkou](../../technika/cgm-pripominky-a-kontroly.md) · [Index](../README.md)

21 z 50 definic: vybrané čisté a čtecí helpery, vnořený pojmenovaný dayAt a datový typ zrušení. Přesná původní těla prošla 64 izolovanými případy; dalších 29 stavových definic a samostatný recordtyp jsou v [navazující referenci](denni-pripominka-stav.md). Odpovědnost typu je zdrojový rozbor, jeho konstruktor a serializace mají vykonané případy.

<a id="symbol-fb3356f43114a8c5"></a>
## `InsulinDoseReminderService.followUpNotifId`

**ID:** `SYMBOL-fb3356f43114a8c5` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:165`

```dart
static int followUpNotifId(int index)
```

Převede pořadí následného výskytu na pevné ID budíku.

**Vstupy, výsledek, účinky a meze:** Vrací 7000+index bez omezení rozsahu. Běžné plánování sedmi výskytů používá indexy 1–6, tedy 7001–7006; záporný nebo jiný index helper sám neodmítá. Bez I/O. Používá jej sestavení desired série a výslovný úklid pevných ID. Nový test ověřil běžné i neplatné pořadí, nikoli skutečný OS budík.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-b7efa4e4d5a07903"></a>
## `InsulinDoseReminderService.nextFireAt`

**ID:** `SYMBOL-b7efa4e4d5a07903` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:182`

```dart
static DateTime? nextFireAt(SharedPreferences prefs, DateTime now)
```

Vrátí první položku seznamu vypočtených termínů nebo null.

**Vstupy, výsledek, účinky a meze:** Přebírá prefs a místní now, volá nextFireAts s výchozím count = 1. Vypnutá připomínka dává null. Budoucí snooze má přednost před pravidelným termínem; tato první položka není obecná matematická nejnižší hodnota vícečetné série. Neplánuje plugin ani nic neukládá.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-6cb375233e7b7558"></a>
## `InsulinDoseReminderService.nextFireAts`

**ID:** `SYMBOL-6cb375233e7b7558` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:194`

```dart
static List<DateTime> nextFireAts(
    SharedPreferences prefs,
    DateTime now, {
    int count = 1,
  })
```

Sestaví požadovaný počet místních termínů, nejprve případné odložení.

**Vstupy, výsledek, účinky a meze:** Count<=0 nebo chybějící/false enabled vrací prázdný List. Budoucí snooze>now přidá jako první. Hour/minute jsou výchozí 8:00. Dnešek začne jen při now přísně před jeho časem, bez dnešního lastFired a platného zrušení; jinak zítra. Přidává kalendářní DateTime jednotlivých dnů do count. Seznam neřadí ani nededuplikuje: snooze 09:00 při now 07:00 a plánu 08:00 může dát 09:00,08:00,zítra 08:00; shodný snooze může čas zdvojit. Syrové hour/minute helper nevaliduje a DateTime je normalizuje. Bez zápisu nebo pluginu; DST 8:00 ověřeno v místním pásmu Praha na 23/25 h dnech.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-fb9b575e9bfa6d06"></a>
## `InsulinDoseReminderService.nextFireAts.dayAt`

**ID:** `SYMBOL-fb9b575e9bfa6d06` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:221`

```dart
DateTime dayAt(int offset)
```

Vytvoří termín pro konkrétní kalendářní posun dne.

**Vstupy, výsledek, účinky a meze:** Pojmenovaný vnořený helper uzavírá now/hour/minute a vrací DateTime(now.year,now.month,now.day+offset,hour,minute). Nepřičítá pevné 24 h, proto běžná hodina 8:00 zůstala při testovaných změnách času stejná. Nevaliduje mezní nebo neexistující místní hodinu. Vykonán uvnitř původního nextFireAts, nevkládán do nosiče podruhé.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-6d28a082e63e4261"></a>
## `InsulinDoseReminderService.dayKey`

**ID:** `SYMBOL-6d28a082e63e4261` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:239`

```dart
static String dayKey(DateTime d)
```

Vytvoří kompatibilní textový klíč kalendářního dne.

**Vstupy, výsledek, účinky a meze:** Vrací year-month-day bez doplňování nul z polí dodaného DateTime. Sám nevolá toLocal ani nepřevádí pásmo. Volající používá pro denní připomínku místní čas. Zápis 2026-1-2 je jiný než běžné ISO 2026-01-02; neměnit jej dokumentací kvůli již uloženým markerům. Bez I/O.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-4e78aa3a95cfd88b"></a>
## `InsulinDoseReminderService.buildSpec`

**ID:** `SYMBOL-4e78aa3a95cfd88b` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:243`

```dart
static NotificationSpec buildSpec(
    SharedPreferences prefs, {
    String? payload,
  })
```

Připraví neutrální text a kanál připomínky podle uložených hodnot.

**Vstupy, výsledek, účinky a meze:** Čte units double default 10 U, type String defaultlong a jazyk defaultcs, volá textPripominky a vytvoří NotificationSpec s IDkanálu insulin_dose_reminder, názvem/popisným textem a dodaným nullable payloadem. Payload kind nevytváří sám; dodává jej plánování nebo doručení. Žádný pokyn k nové vypočtené dávce, show nebo zápis dávky zde není. Původní metoda byla vykonána s RAMspecnosičem; skutečný společný typ/gateway mají samostatnou referenci.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-aa79a6f336aa3caa"></a>
## `InsulinDoseReminderService.formatUnits`

**ID:** `SYMBOL-aa79a6f336aa3caa` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:269`

```dart
static String formatUnits(double units)
```

Zformátuje počet jednotek do textu s nejvýše dvěma desetinnými místy.

**Vstupy, výsledek, účinky a meze:** Pro hodnotu shodnou s roundToDouble vrací toStringAsFixed(0). Jinak použije dvě desetiny, odstraní koncové nuly a zamění tečku za čárku. To zaokrouhluje zobrazení, nikoli uložené U. Neodstraní samotnou desetinnou tečku:0,001 U vede na 0,. NaN/Infinity neodmítá; UI této připomínky nabízí celé 1–60 U, helper je ale používán i jinde. Bez validace klinické velikosti, I/O nebo zaokrouhlení dávky na krok pera.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-dbc5dd5808edccfb"></a>
## `InsulinDoseReminderService.contentFingerprint`

**ID:** `SYMBOL-dbc5dd5808edccfb` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:280`

```dart
static String contentFingerprint(SharedPreferences prefs)
```

Složí porovnávací text obsahu budíku pro rozhodnutí o přenasazení.

**Vstupy, výsledek, účinky a meze:** Spojí znakem svislé čáry specVersion, units(default 10), type(long), pen(prázdný), after(auto), aktivní accountID(nullable) a jazyk(cs). Nejde o kryptografický otisk ani autorizaci, oddělovače/mezery v hodnotách neescapuje. Hour/minute nejsou součástí, jejich změnu porovnává plánovač podle termínů. Čte cache prefs bez reload a nic nezapisuje. Používá jej ensureAlarmArmed; nová karta nepředstavuje dokončený runtime přezkum této celé stavové metody.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-6e97f98ef7bc0918"></a>
## `InsulinDoseReminderService.textPripominky`

**ID:** `SYMBOL-6e97f98ef7bc0918` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:295`

```dart
static ({String title, String body}) textPripominky({
    required double jednotky,
    required String typ,
    String jazyk = 'cs',
  })
```

Vytvoří titulek a podmíněný text denní připomínky.

**Vstupy, výsledek, účinky a meze:** Vrací record(title,body) pro jednotkyU, typ a jazyk cs/en/sk. Jen přesný long je pomalý, ostatní typy použijí rychlý; neznámý jazyk českou větev. Formátované jednotky mají v angličtině tečku. Text se ptá podle již podané dávky a nenese současný stav deníku, který může být při pozdějším doručení jiný. Nevyhodnocuje CGM/IOB ani vhodnost plánovaných jednotek a neukládá záznam.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-0df2996640289d85"></a>
## `InsulinDoseReminderService.textZruseni`

**ID:** `SYMBOL-0df2996640289d85` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:329`

```dart
static String textZruseni(ZruseniPripominky z, {String jazyk = 'cs'})
```

Připraví řádek vysvětlující uložené zrušení dnešní připomínky.

**Vstupy, výsledek, účinky a meze:** Z dodaného snapshotu ZruseniPripominky formátuje jednotky, místní hodinu dávky a naplánovanou hodinu/minutu. Podporuje en/sk, jinak cs. Sám neověřuje platnost snapshotu, existenci dávky nebo nynější účet; to je práce volajícího a aktualizačních cest. Řádek přehledu používá tuto metodu po načtení dnesniZruseni. Bez I/O.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-801f3c7f093dc53f"></a>
## `InsulinDoseReminderService._hhmm`

**ID:** `SYMBOL-801f3c7f093dc53f` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:348`

```dart
static String _hhmm(DateTime t)
```

Převede hodinová pole dodaného DateTime na HH:MM.

**Vstupy, výsledek, účinky a meze:** Přidá úvodní nuly pomocí padLeft(2) pro hour/minute. Sám nepřevádí pásmo nebo epochu, nepřidává datum či vteřiny. Používají jej text zrušení a diagnostické výpisy. Původní helper byl vykonán přes textZruseni; bez zápisu nebo měření skutečného času události.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-ee7c085065e69e21"></a>
## `InsulinDoseReminderService.dnesniZruseni`

**ID:** `SYMBOL-ee7c085065e69e21` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:351`

```dart
static ZruseniPripominky? dnesniZruseni(
    SharedPreferences prefs,
    DateTime now,
  )
```

Ověří den, plánovaný čas a typ uloženého zrušení.

**Vstupy, výsledek, účinky a meze:** Dekódování kZrusenoDnes včetně prvního getString je v try; poškozený záznam vede na null. Poté porovná den s dayKey(now), hodinu/minutu s uloženým plánem(default 8:00) a typ(defaultlong). Čtení těchto pozdějších preferencí už není v témže catch. Neověřuje enabled, pero, jednotky, identitu dávky nebo účet; změna těchto položek sama snapshot nezneplatní. Neplatný marker neodstraňuje. Bez I/O zápisu.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-2e9a8fe6297c78c7"></a>
## `InsulinDoseReminderService.dnesniZrusena`

**ID:** `SYMBOL-2e9a8fe6297c78c7` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:377`

```dart
static bool dnesniZrusena(SharedPreferences prefs, DateTime now)
```

Vrátí pouze boolean dostupnosti platného dnešního snapshotu.

**Vstupy, výsledek, účinky a meze:** Deleguje dnesniZruseni(prefs,now)!=null. Přidává jen převod null→false, nemá další enabled nebo vlastnickou kontrolu a nemaže starou hodnotu. Používají ji plánování a smyčka doručení; význam musí zůstat shodný s širší metodou. Vykonána v nových případech markerů a plánování.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-ce722420552507dc"></a>
## `InsulinDoseReminderService.rusiDnesniPripominku`

**ID:** `SYMBOL-ce722420552507dc` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:381`

```dart
static bool rusiDnesniPripominku(
    SharedPreferences prefs, {
    required String typ,
    String? pero,
    required DateTime cas,
    required DateTime now,
  })
```

Rozhodne, zda konkrétní záznam dávky splňuje pravidlo zrušení dnešní připomínky.

**Vstupy, výsledek, účinky a meze:** Vyžaduje enabled, přesně shodný typ, při nastaveném peru shodné trimované pero a pro rapid vždy nastavené pero. Now musí být přísně před místním plánem a lastFiredDate jiný než dnešek. Cas převede toLocal, vyžaduje stejný kalendářní den a uzavřené okno[plán−3 h,plán]. Velikost dávky není vstupem, prostřik ani stav účtu se zde neposuzují. Nevyžaduje cas<=now; budoucí cas uvnitř okna může vrátit true. Jen čisté rozhodnutí nad cache, nikoli provedený výmaz budíku nebo ověření podání.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-7dcffa4486020476"></a>
## `InsulinDoseReminderService.jeDavkaZruseni`

**ID:** `SYMBOL-7dcffa4486020476` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:510`

```dart
static bool jeDavkaZruseni(
    ZruseniPripominky z, {
    required String? idDavky,
    required DateTime cas,
    required double jednotky,
  })
```

Při opravě či smazání pozná dávku, která drží zrušení připomínky.

**Vstupy, výsledek, účinky a meze:** Pokud snapshot i volající mají nenull idDavky, rozhodne pouze jejich přesná rovnost, bez kontroly času a U. Jinak používá absolutní rozdíl času přísně<1000 ms a U přísně<0,005. Přesně 1 s nebo 0,005 U neprojde, i když komentář shrnuje toleranci jako ±1 s. Typ a pero nejsou vstupem této identity. Nejde o obecnou deduplikaci klinických dávek, nic nemaže.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-c40d3ad5d31f8588"></a>
## `InsulinDoseReminderService.patriAktivnimuUctu`

**ID:** `SYMBOL-c40d3ad5d31f8588` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:856`

```dart
static bool patriAktivnimuUctu(
    SharedPreferences prefs,
    int? ucetPriNasazeni,
  )
```

Ověří zapnutí připomínky a rovnost aktuálního ID s dříve zachyceným ID.

**Vstupy, výsledek, účinky a meze:** Vrací enabled(defaultfalse) && prefs.accountID==ucetPriNasazeni. Při obou null a enabledtrue vrátí true; nemá autentizaci, kontrolu generace nebo vlastní reload. Používá se po asynchronním nasazení, jehož reload provádí volající. Vykonaný čistý guard není důkazem kompletní odolnosti při přepnutí účtu.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-b5fd61ea3370bade"></a>
## `InsulinDoseReminderService.vsechnaIdSerie`

**ID:** `SYMBOL-b5fd61ea3370bade` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:867`

```dart
static List<int> vsechnaIdSerie()
```

Vrátí seznam pevných ID používaný při důkladném úklidu připomínky.

**Vstupy, výsledek, účinky a meze:** Obsahuje 4500 a 7001 až 7007 včetně. Je to osmID, ačkoli běžné arming okno má sedm výskytů (primární+šest dalších). Dodatečné 7007 je součástí úklidového rozsahu. Bez pluginového volání, přístupu k markerům nebo ověření úspěchu zrušení; původní seznam byl vykonán samostatně.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-f2bb87d594e0900c"></a>
## `ZruseniPripominky`

**ID:** `SYMBOL-f2bb87d594e0900c` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1457`

```dart
class ZruseniPripominky
```

Uchovává snapshot dávky a plánu, který zrušil dnešní připomínku.

**Vstupy, výsledek, účinky a meze:** Neměnný typ nese den, lokální casDavky, jednotkyU, hodinu/minutu připomínky, typ inzulinu a nullable idDavky. Nenese pero, účet, příznak prostřiku nebo potvrzení nativního zrušení. Odpovědnost třídy má zdrojový rozbor; její původní konstruktor a obě serializační metody se skutečně vykonaly. Používají ji denní validace, řádek přehledu a návazné stavové změny dávky.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-89fcfb8dda743bd1"></a>
## `ZruseniPripominky.new`

**ID:** `SYMBOL-89fcfb8dda743bd1` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1461`

```dart
const ZruseniPripominky({
    required this.den,
    required this.casDavky,
    required this.jednotky,
    required this.hodina,
    required this.minuta,
    required this.typ,
    this.idDavky,
  })
```

Uloží dodané údaje snapshotu bez další validace.

**Vstupy, výsledek, účinky a meze:** Const konstruktor vyžaduje den/casDavky/jednotky/hodinu/minutu/typ a nepovinně identitu. Neověřuje kalendářní formát dne, rozsah času, kladné U nebo existenci dávky. Nevytváří vlastní čas ani zápis. Snapshot vytvořený mimo správného volajícího proto sám není důkaz platného podání nebo zrušení.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-3d4e2cd705c4d3c7"></a>
## `ZruseniPripominky.doJson`

**ID:** `SYMBOL-3d4e2cd705c4d3c7` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1494`

```dart
String doJson()
```

Serializuje snapshot pro místní preferenci zrušení.

**Vstupy, výsledek, účinky a meze:** Vrací JSON String s den, cas_davky_ms, u, hodina, minuta, typ a jen při nenull idDavky také id. Epochové ms nezachovávají jméno původního pásma; zpětný konstruktor používá místní pásmo procesu. Nezapisuje prefs ani plugin a nevaliduje hodnoty. Původní metoda byla vykonána v roundtrip a markerových případech.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).

<a id="symbol-cbac743a3cd5abd6"></a>
## `ZruseniPripominky.zJson`

**ID:** `SYMBOL-cbac743a3cd5abd6` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1504`

```dart
static ZruseniPripominky? zJson(String? raw)
```

Načte snapshot z JSON nebo vrátí null pro chybějící text.

**Vstupy, výsledek, účinky a meze:** Null/prázdný raw vrací null. Jinak vyžaduje JSON mapu a povinné String den/typ a číselné cas_davky_ms/u/hodina/minuta; čas/hodinu/minutu převádí toInt, U toDouble. ID zachová jen při String, jiný typ použije jako starší null identitu. Nemá catch nebo kontrolu rozsahů; vadný povinný údaj vyhodí. DnesniZruseni chybu dekódování obaluje, přímý volající ji může dostat. Bez perzistence nebo změny budíků.

**Souvislosti:** [Termíny, obsah, zrušení a identita](../../technika/denni-pripominka-plan.md); [společný plánovač](../../technika/presne-budiky.md) a [historie s klepnutím](../../technika/historie-a-klepnuti.md).
