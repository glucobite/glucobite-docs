# IOB časová osa a informační upozornění — 29 jednotek

[Reference](../README.md) · [Tok dat a hranice výsledků](../../technika/iob-casova-osa-a-upozorneni.md) · [Mobilní IOB výpočet](../../technika/iob-mobil.md) · [Serverová korekční upozornění](../../technika/korekcni-upozorneni.md) · [Box a skrytí rad](korekcni-upozorneni-box.md)

Tato vrstva přenáší body serverové osy, žádá o její přepočet, ukazuje aktuálně nenačtené parametry a připravuje informační upozornění. Sama nepočítá zbývající IOB ani novou dávku. Příjem požadavku není dokončený přepočet, prázdný seznam nemusí znamenat známou nulovou osu a viditelná rada není odborným potvrzením vhodnosti korekce.

Reference pokrývá celé čtyři vlastní zdroje a všech 29 původních jednotek. Příklady jsou syntetické **NOT_EXECUTED**. Předchozí výpočty IOB, serverové podmínky a paměť skrytí boxu jsou navazující kontrakty; jejich staré kontroly se zde neopakují.

## Obsah

- [`IOBTimelineService`](#symbol-6c9315f5663d0491).
- [`IOBTimelineService.new`](#symbol-287efc4736062800).
- [`IOBTimelineService.getTimeline`](#symbol-6cf3d50ba8df954f).
- [`IOBTimelineService.getTimeline.@map:1`](#symbol-8cf409380ee7a88c).
- [`IOBTimelineService.triggerRecalculation`](#symbol-9e9c885301d8723f).
- [`IOBTimelineService.triggerRecalculation.@map:1`](#symbol-2088da0cd651a40c).
- [`IOBTimelineService.triggerRecalculation.@validateStatus:1`](#symbol-a7f5e8f320e5cd9a).
- [`IOBTimelineService.triggerFullRecalculation`](#symbol-2a70177d1aaf1d40).
- [`IOBTimelineService.triggerFullRecalculation.@validateStatus:1`](#symbol-af4e967dcd79092b).
- [`UpozorneniKorekceKod`](#symbol-b856905eaa390979).
- [`UpozorneniKorekce`](#symbol-fe0b9d7b619c9ff4).
- [`UpozorneniKorekce.new`](#symbol-0220e6e2135f719e).
- [`UpozorneniKorekce.kodText`](#symbol-0f38618b9b13208c).
- [`UpozorneniKorekce.fromJson`](#symbol-f6fc64d44a941fd1).
- [`UpozorneniKorekce.==`](#symbol-d31b048d36aa61f2).
- [`UpozorneniKorekce.hashCode`](#symbol-258a467b0071b9c3).
- [`UpozorneniKorekce.toString`](#symbol-5ac223bb163a3c92).
- [`_konecne`](#symbol-b24f55bb9aa597a5).
- [`zaokrouhliIobProText`](#symbol-2ef8a9f5b114f91f).
- [`upozorneniKorekce`](#symbol-c5346028c21f7fc4).
- [`korekcniCilProUpozorneni`](#symbol-0d1bea615171b30e).
- [`posledniJidloDo`](#symbol-8a5329f46999ad43).
- [`IOBPoint`](#symbol-41d513b31789629b).
- [`IOBPoint.new`](#symbol-1fe3f646cb2dbdab).
- [`IOBPoint.fromJson`](#symbol-89ab0ff3e92a31c4).
- [`IobParametryNenacteneNote`](#symbol-ddc3de9eff94ed48).
- [`IobParametryNenacteneNote.new`](#symbol-52bf60bdac0ecb60).
- [`IobParametryNenacteneNote.build`](#symbol-27ffbfe9dd4cac3f).
- [`IobParametryNenacteneNote.build.@builder:1`](#symbol-b65ee7f71266e80f).

<a id="symbol-6c9315f5663d0491"></a>
### `IOBTimelineService`

**ID:** `SYMBOL-6c9315f5663d0491` · **Druh:** `class` · **Umístění:** `mobile/lib/core/services/iob_timeline_service.dart:9`–`83`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
class IOBTimelineService
```

**Účel:** Zpřístupní serverové body časové osy a požadavky na její přepočet.

**Vstupy:** Injektované Dio, hours nebo nullable počáteční časy požadavků.

**Výsledek:** Instance se třemi asynchronními metodami a referencí na Dio.

**Postup a invarianty:** Skládá GET timeline a dva POST požadavky; lokálně nepočítá IOB. Komentovaný mutex je serverová souvislost, nikoli lokální zámek této třídy.

**Vedlejší účinky:** Používá síť a debugPrint až uvnitř metod; konstrukce sama jen uloží referenci.

**Chyby a meze:** Chyby čtení se mapují na prázdný seznam, chyby žádosti o přepočet na false. Tyto hodnoty nerozlišují podrobný důvod.

**Volající a návaznosti:** Scan a undo prostřiku vytvářejí službu nad ApiClient.dio; import nového pera volá full. Pro getTimeline nebyl nalezen aktivní caller v mobile/lib.

**Čas a souběh:** Bez cache, polling, vlastního mutexu, retry, timeru a vlastního timeoutu. Server/účet závisí na injektovaném Dio, třída nemá generační guard při přepnutí.

**Pole a konstanty pod vlastníkem:**

- `_dio`: `Dio`. Sdílená injektovaná reference klienta, ne nový účetní klient.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoření služby nad synteticky dodaným Dio samo nespustí GET ani přepočet; až volání příslušné metody představuje požadavek.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-287efc4736062800"></a>
### `IOBTimelineService.new`

**ID:** `SYMBOL-287efc4736062800` · **Druh:** `constructor` · **Umístění:** `mobile/lib/core/services/iob_timeline_service.dart:12`–`12`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
IOBTimelineService({required Dio dio});
```

**Účel:** Uloží HTTP klienta pro pozdější požadavky.

**Vstupy:** Required Dio dio.

**Výsledek:** Nová služba s final _dio.

**Postup a invarianty:** Přiřadí předanou referenci; nevytváří nový Dio, účet, interceptor ani cookie úložiště.

**Vedlejší účinky:** Sám nemění dávky, IOB, databázi ani nastavení.

**Chyby a meze:** Bez vlastní validace klienta; pozdější síťové nebo dekódovací chyby řeší metody.

**Volající a návaznosti:** Pen scan helper, undo a add-pen wizard předávají GetIt ApiClient.dio.

**Čas a souběh:** Nezavádí lifecycle cancellation nebo nezávislé uzavírání sdíleného Dio.

**Konkrétní příklad — NOT_EXECUTED:** Po konstrukci s Dio A služba drží A; konstruktor nevolá create ApiClient ani start výpočtu.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-6cf3d50ba8df954f"></a>
### `IOBTimelineService.getTimeline`

**ID:** `SYMBOL-6cf3d50ba8df954f` · **Druh:** `method` · **Umístění:** `mobile/lib/core/services/iob_timeline_service.dart:15`–`28`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
Future<List<IOBPoint>> getTimeline({int hours = 24});
```

**Účel:** Načte a převede serverový seznam bodů IOB.

**Vstupy:** Named int hours=24; předá se přímo query hours bez místního omezení.

**Výsledek:** `Future<List<IOBPoint>>` v pořadí odpovědi, případně nový prázdný seznam; nevrací zvláštní stav chyby.

**Postup a invarianty:** GET /api/v1/iob/timeline s očekávaným `List<dynamic>`. Null data se změní na prázdný vstup; všechny položky se mapují přes IOBPoint.fromJson a materializují do nového seznamu. Neřadí, neslučuje ani neodstraňuje neplatné jednotlivé body.

**Vedlejší účinky:** GET požadavek a při chybě debugPrint; žádný místní zápis či IOB výpočet.

**Chyby a meze:** Celý request i mapování jsou v jednom try. Chyba sítě, top-level typu, map castu či libovolného jednoho bodu vede k debug logu a [], bez částečného výsledku nebo rozlišení od úspěšné prázdné osy.

**Volající a návaznosti:** Ve vlastním mobile/lib byla nalezena jen deklarace; serverová route omezuje hours na 1–168 a řadí vlastní uživatelské body vzestupně. To není důkaz zapojeného grafu.

**Čas a souběh:** Žádný lokální timeout, cache, periodické obnovování nebo retry. Používá pravidla injektovaného Dio.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická odpověď obsahuje jeden platný bod a druhý s chybným timestamp: mapovací chyba vede k celkovému [], ne k seznamu prvního bodu.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-8cf409380ee7a88c"></a>
### `IOBTimelineService.getTimeline.@map:1`

**ID:** `SYMBOL-8cf409380ee7a88c` · **Druh:** `callback` · **Umístění:** `mobile/lib/core/services/iob_timeline_service.dart:22`–`22`.

**Očekávané kontextové rozhraní callbacku, bez tvrzení o typu odvozeném analyzérem:**

```dart
IOBPoint Function(dynamic j)
```

**Účel:** Převede jednu položku serverového seznamu na IOBPoint.

**Vstupy:** Očekávaný kontrakt IOBPoint Function(dynamic j) nad `List<dynamic>`; j se castuje na `Map<String,dynamic>`.

**Výsledek:** Jeden IOBPoint nebo propagovaná chyba do vlastníka mapování.

**Postup a invarianty:** Provede explicitní map cast a předá jej factory; žádný skip nebo náhradní bod.

**Vedlejší účinky:** Sám nemění dávky, IOB, databázi ani nastavení.

**Chyby a meze:** Neplatná položka propaguje; obklopující getTimeline ji zachytí jako chybu celého seznamu.

**Volající a návaznosti:** Pouze getTimeline.map a následné toList.

**Čas a souběh:** Synchronous callback při materializaci, bez asynchronního dotazu za každý bod.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická položka j=7 neprojde map castem; vlastník mapování vrátí celkový prázdný seznam.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-9e9c885301d8723f"></a>
### `IOBTimelineService.triggerRecalculation`

**ID:** `SYMBOL-9e9c885301d8723f` · **Druh:** `method` · **Umístění:** `mobile/lib/core/services/iob_timeline_service.dart:32`–`56`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
Future<bool> triggerRecalculation({List<DateTime>? newDoseTimestamps});
```

**Účel:** Požádá o inkrementální serverový přepočet časové osy.

**Vstupy:** Nullable `List<DateTime>` newDoseTimestamps; default null.

**Výsledek:** `Future<bool>`: true po normálně vrácené a typově čitelné odpovědi, false po zachycené chybě; není to výsledek IOB výpočtu.

**Postup a invarianty:** Připraví prázdnou mapu. Jen neprázdné časy po UTC ISO konverzi vloží do new_dose_timestamps; pošle POST /api/v1/iob/recalculate s vlastním 2xx validateStatus. Nullable String status použije pouze do logu, známé hodnoty neověřuje.

**Vedlejší účinky:** POST požadavek a debugPrint; klient sám nepřepisuje žádný bod IOB.

**Chyby a meze:** Špatný typ response.status nebo request/mapovací chyba je zachycena a vrátí false. Chybějící/null status dává prázdný logový řetězec a může vrátit true.

**Volající a návaznosti:** Scan po newCount>0 a úspěšné undo prostřiku; callery spouštějí sync i přepočet unawaited a ignorují bool. Jejich onError nevyhodnocuje zachycené false.

**Čas a souběh:** Server provádí práci na pozadí a může žádost zařadit při běžícím jobu. Klient nečeká na dokončení, neověřuje následné body, neserializuje sync před recalc.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická normální odpověď HTTP202 s data=null vede ke status prázdnému řetězci a true; nedokládá dokončený přepočet.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-2088da0cd651a40c"></a>
### `IOBTimelineService.triggerRecalculation.@map:1`

**ID:** `SYMBOL-2088da0cd651a40c` · **Druh:** `callback` · **Umístění:** `mobile/lib/core/services/iob_timeline_service.dart:39`–`39`.

**Očekávané kontextové rozhraní callbacku, bez tvrzení o typu odvozeném analyzérem:**

```dart
String Function(DateTime t)
```

**Účel:** Převede předaný čas dávky do serverového formátu.

**Vstupy:** Očekávaný kontrakt String Function(DateTime t) z předaného seznamu.

**Výsledek:** UTC ISO8601 řetězec pro jednu položku.

**Postup a invarianty:** Volá t.toUtc().toIso8601String(); pořadí, duplicity a budoucí časy nefiltruje.

**Vedlejší účinky:** Sám nemění dávky, IOB, databázi ani nastavení.

**Chyby a meze:** Bez vlastního catch; případná chyba materializace propadne do triggerRecalculation catch.

**Volající a návaznosti:** Pouze neprázdný seznam v triggerRecalculation.

**Čas a souběh:** Synchronous převod, nevytváří aktuální čas a nemění původní DateTime.

**Konkrétní příklad — NOT_EXECUTED:** Dva stejné syntetické DateTime v seznamu vytvoří dva odpovídající UTC řetězce; callback nededuplikuje.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-a7f5e8f320e5cd9a"></a>
### `IOBTimelineService.triggerRecalculation.@validateStatus:1`

**ID:** `SYMBOL-a7f5e8f320e5cd9a` · **Druh:** `callback` · **Umístění:** `mobile/lib/core/services/iob_timeline_service.dart:46`–`46`.

**Očekávané kontextové rozhraní callbacku, bez tvrzení o typu odvozeném analyzérem:**

```dart
bool Function(int? status)
```

**Účel:** Určí přijatelné HTTP status kódy pro inkrementální POST.

**Vstupy:** Dio ValidateStatus: bool Function(int? status).

**Výsledek:** Bool, true přesně pro nenull status od 200 včetně do 300 mimo.

**Postup a invarianty:** Test s!=null && s>=200 && s<300; neomezuje jen komentované200/202.

**Vedlejší účinky:** Sám nemění dávky, IOB, databázi ani nastavení.

**Chyby a meze:** Callback neposuzuje JSON status ani dokončenost serverové práce. Síťové chyby řeší vlastník.

**Volající a návaznosti:** Options.validateStatus v triggerRecalculation.

**Čas a souběh:** Synchronous test odpovědi spravované Dio, žádné čekání/polling.

**Konkrétní příklad — NOT_EXECUTED:** Pro syntetické 299 je výsledek true, pro 300 nebo null false; tím se neověřuje obsah odpovědi.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-2a70177d1aaf1d40"></a>
### `IOBTimelineService.triggerFullRecalculation`

**ID:** `SYMBOL-2a70177d1aaf1d40` · **Druh:** `method` · **Umístění:** `mobile/lib/core/services/iob_timeline_service.dart:60`–`82`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
Future<bool> triggerFullRecalculation({DateTime? fromTimestamp});
```

**Účel:** Požádá o plnější serverový přepočet časové osy.

**Vstupy:** Nullable DateTime fromTimestamp; default null.

**Výsledek:** `Future<bool>` pro průchod žádosti, nikoli dokončenost nebo klinickou platnost osy.

**Postup a invarianty:** Při neprázdném čase přidá from_timestamp jako UTC ISO; jinak pošle prázdnou mapu na POST /api/v1/iob/recalculate-full. Použije nenull 2xx validator. Status odpovědi castuje na nullable String jen pro log a pak vrátí true.

**Vedlejší účinky:** POST a diagnostický log; žádný lokální IOB výpočet.

**Chyby a meze:** Jakákoli zachycená chyba v request/decode/log přípravě vede k debugPrint a false; chybějící status sám úspěch nepotlačí.

**Volající a návaznosti:** AddPenWizard při newCount>0 volá bez fromTimestamp a ignoruje bool v unawaited .then. Serverová route zadá background práci nebo ji spojí s frontou.

**Čas a souběh:** Bez client-side limitu historického okna, timeoutu nebo mutexu. Přesné serverové okno patří přijatému backend kontraktu; slovo full není garance všeho historického obsahu.

**Konkrétní příklad — NOT_EXECUTED:** Syntetické volání bez fromTimestamp připraví {}. True ze žádosti neprokazuje, že jsou veškeré historické body už hotové.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-af4e967dcd79092b"></a>
### `IOBTimelineService.triggerFullRecalculation.@validateStatus:1`

**ID:** `SYMBOL-af4e967dcd79092b` · **Druh:** `callback` · **Umístění:** `mobile/lib/core/services/iob_timeline_service.dart:72`–`72`.

**Očekávané kontextové rozhraní callbacku, bez tvrzení o typu odvozeném analyzérem:**

```dart
bool Function(int? status)
```

**Účel:** Určí přijatelné status kódy full POST.

**Vstupy:** Dio ValidateStatus: bool Function(int? status).

**Výsledek:** True pro nenull 200–299, jinak false.

**Postup a invarianty:** Stejný doslovný konjunktivní test, ale samostatný callback full požadavku.

**Vedlejší účinky:** Sám nemění dávky, IOB, databázi ani nastavení.

**Chyby a meze:** Není to test známé hodnoty response.data.status nebo dokončení.

**Volající a návaznosti:** Options.validateStatus v triggerFullRecalculation.

**Čas a souběh:** Synchronous vyhodnocení kódu, bez retry.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický204 projde callbackem, ačkoli neobsahuje žádný doklad výpočtu; 400 neprojde.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-b856905eaa390979"></a>
### `UpozorneniKorekceKod`

**ID:** `SYMBOL-b856905eaa390979` · **Druh:** `enum` · **Umístění:** `mobile/lib/core/utils/upozorneni_korekce.dart:28`–`28`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
enum UpozorneniKorekceKod { n1, n2, n3 }
```

**Účel:** Vymezí tři známé druhy informačního upozornění.

**Vstupy:** Hodnoty enum n1,n2,n3; žádné číselné vstupy.

**Výsledek:** Typ kódu, který DTO a producent používají odděleně od textu.

**Postup a invarianty:** Domácí enum má lowercase varianty, kodText je mapuje na wire N1/N2/N3. Enum sám nevyhodnocuje podmínky ani prioritu.

**Vedlejší účinky:** Pouze čistá hodnota v paměti; žádná změna dávky, IOB, cíle, alarmu nebo DB.

**Chyby a meze:** Neznámý serverový řetězec musí řešit parser, není čtvrtou enum variantou.

**Volající a návaznosti:** UpozorneniKorekce, parser, čistý producent a již přijatý box.

**Čas a souběh:** Bez časového stavu nebo ukládání.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický serverový kód N4 nemá vlastní enum variantu; parser jej vrátí jako null, nikoli jako n3.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-fe0b9d7b619c9ff4"></a>
### `UpozorneniKorekce`

**ID:** `SYMBOL-fe0b9d7b619c9ff4` · **Druh:** `class` · **Umístění:** `mobile/lib/core/utils/upozorneni_korekce.dart:32`–`78`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
class UpozorneniKorekce
```

**Účel:** Nese druh rady a volitelná doprovodná data.

**Vstupy:** Final UpozorneniKorekceKod kod, DateTime? jidloV a double? iobU.

**Výsledek:** Neměnná datová instance se serializačním parserem, kódovým getterem, rovností, hash a diagnostickým textem.

**Postup a invarianty:** Přímý konstruktor nevynucuje závislost kódu a polí; parser požaduje čas pro N1 a číslo pro N3. Text serveru není polem tohoto objektu.

**Vedlejší účinky:** Pouze čistá hodnota v paměti; žádná změna dávky, IOB, cíle, alarmu nebo DB.

**Chyby a meze:** Přítomná instance není důkaz splnění fyziologické podmínky nebo viditelné rady; zobrazení a skrytí vlastní jiný widget.

**Volající a návaznosti:** Čistý lokální producent, server DTO parser a UpozorneniKorekceBox.

**Čas a souběh:** Žádné vlastní vypršení, účetní identita nebo ukládání skrytí.

**Pole a konstanty pod vlastníkem:**

- `kod`: `UpozorneniKorekceKod`. Druh datové rady.
- `jidloV`: `DateTime?`. Čas doprovázející zejména N1.
- `iobU`: `double?`. Hodnota pro text zejména N3; není přepis dávky.

**Konkrétní příklad — NOT_EXECUTED:** Přímý syntetický objekt n3 s iobU=null lze konstrukčně vytvořit; pouze fromJson má pro takovou N3 dodatečnou vstupní bránu.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-0220e6e2135f719e"></a>
### `UpozorneniKorekce.new`

**ID:** `SYMBOL-0220e6e2135f719e` · **Druh:** `constructor` · **Umístění:** `mobile/lib/core/utils/upozorneni_korekce.dart:33`–`33`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
const UpozorneniKorekce(UpozorneniKorekceKod kod, {DateTime? jidloV, double? iobU});
```

**Doslovný konstruktorový zápis ve zdroji:**

```dart
const UpozorneniKorekce(this.kod, {this.jidloV, this.iobU});
```

**Účel:** Přiřadí kód a volitelná data rady.

**Vstupy:** Povinný poziční UpozorneniKorekceKod kod; named DateTime? jidloV a double? iobU default null.

**Výsledek:** Const-capable datový objekt.

**Postup a invarianty:** Přímo přiřadí tři final pole, nezaokrouhluje IOB a nedoplňuje čas.

**Vedlejší účinky:** Pouze čistá hodnota v paměti; žádná změna dávky, IOB, cíle, alarmu nebo DB.

**Chyby a meze:** Nevynucuje N1⇒jidloV ani N3⇒iobU. Neposkytuje obsahovou validaci hodnot.

**Volající a návaznosti:** Lokální producent vytváří N2 bez dat, N1 s časem a N3 s textově zaokrouhleným IOB; parser je druhá cesta.

**Čas a souběh:** Bez hodin, timeru a sdíleného stavu.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický constructor n1 bez jidloV pouze uloží null; není totožný s parserovou cestou, která takový N1 z mapy odmítne.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-0f38618b9b13208c"></a>
### `UpozorneniKorekce.kodText`

**ID:** `SYMBOL-0f38618b9b13208c` · **Druh:** `getter` · **Umístění:** `mobile/lib/core/utils/upozorneni_korekce.dart:40`–`44`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
String get kodText;
```

**Účel:** Převede enum na serverový textový kód.

**Vstupy:** Vlastní pole kod.

**Výsledek:** String N1, N2 nebo N3.

**Postup a invarianty:** Exhaustivní switch nad třemi enum variantami, bez lokalizace a změny čísel.

**Vedlejší účinky:** Pouze čistá hodnota v paměti; žádná změna dávky, IOB, cíle, alarmu nebo DB.

**Chyby a meze:** Žádný fallback pro neznámou serverovou hodnotu; ta se sem jako jiná enum varianta nedostává.

**Volající a návaznosti:** Diagnostické toString a box identifikace.

**Čas a souběh:** Synchronous getter bez cache.

**Konkrétní příklad — NOT_EXECUTED:** Pro syntetický enum n2 getter vrátí přesně N2; nevytvoří text o glykémii nebo rozhodnutí ukázat radu.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-f6fc64d44a941fd1"></a>
### `UpozorneniKorekce.fromJson`

**ID:** `SYMBOL-f6fc64d44a941fd1` · **Druh:** `method` · **Umístění:** `mobile/lib/core/utils/upozorneni_korekce.dart:48`–`64`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
static UpozorneniKorekce? fromJson(Object? json);
```

**Účel:** Dekóduje jednu serverovou položku informační rady.

**Vstupy:** Object? json; přijatá větev vyžaduje Map, uppercase kod, optional jidlo_v a iob_u.

**Výsledek:** UpozorneniKorekce?; neznámý kód, jiný top-level tvar nebo chybějící nutné datum/číslo vede k null.

**Postup a invarianty:** Mapuje N1/N2/N3. String jidlo_v parsuje tryParse, num iob_u převede na double. Pro N1 musí být datum parseovatelné, pro N3 musí být číslo. Jiná volitelná data zachová, text ignoruje; neprovádí znovu prahy upozornění.

**Vedlejší účinky:** Pouze čistá hodnota v paměti; žádná změna dávky, IOB, cíle, alarmu nebo DB.

**Chyby a meze:** Není obecný no-throw kontrakt pro libovolnou implementaci Map. Num hodnotu neověřuje isFinite ani kladnost; parsované datum nepřevádí na local.

**Volající a návaznosti:** BolusCalculator API parser mapuje serverový seznam a whereType zahazuje null. Obal zobrazuje vlastní lokalizované texty.

**Čas a souběh:** Žádná kontrola stáří nebo pořadí; ISO s časovou zónou zůstane ve stavu DateTime.parse, bez explicitní toLocal konverze IOBPointu.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická mapa kod=N3 a iob_u=0 vrátí N3 s 0.0 bez opakování prahu 0.5; mapa N3 bez čísla vrátí null. Text serveru se nepřebírá.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-d31b048d36aa61f2"></a>
### `UpozorneniKorekce.==`

**ID:** `SYMBOL-d31b048d36aa61f2` · **Druh:** `method` · **Umístění:** `mobile/lib/core/utils/upozorneni_korekce.dart:67`–`71`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
bool operator ==(Object other);
```

**Účel:** Porovná tři datové složky upozornění.

**Vstupy:** Object other a vlastní kod,jidloV,iobU.

**Výsledek:** Bool; typově kompatibilní UpozorneniKorekce se shodnými poli.

**Postup a invarianty:** Test other is UpozorneniKorekce a postupně rovnost kod, jidloV, iobU. Neporovnává serverový text nebo skrytí.

**Vedlejší účinky:** Pouze čistá hodnota v paměti; žádná změna dávky, IOB, cíle, alarmu nebo DB.

**Chyby a meze:** Neprovádí numerickou toleranci, zaokrouhlení ani normalizaci časů; chování jednotlivých rovností deleguje hodnotám.

**Volající a návaznosti:** Běžné porovnání datových rad; žádný specifický runtime caller není pro tento operátor předpokládaný.

**Čas a souběh:** Bez časového stavu a vedlejších účinků.

**Konkrétní příklad — NOT_EXECUTED:** Dva syntetické objekty n3 s iobU 1.2 a iobU 1.3 nejsou podle této smlouvy stejné, i když mají shodný kód.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-258a467b0071b9c3"></a>
### `UpozorneniKorekce.hashCode`

**ID:** `SYMBOL-258a467b0071b9c3` · **Druh:** `getter` · **Umístění:** `mobile/lib/core/utils/upozorneni_korekce.dart:74`–`74`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
int get hashCode;
```

**Účel:** Vytvoří hash konzistentní s uloženými složkami pro běžné hash kolekce.

**Vstupy:** kod,jidloV,iobU.

**Výsledek:** int z Object.hash.

**Postup a invarianty:** Zavolá Object.hash(kod,jidloV,iobU), žádný vlastní kryptografický algoritmus nebo stabilní serverový identifikátor.

**Vedlejší účinky:** Pouze čistá hodnota v paměti; žádná změna dávky, IOB, cíle, alarmu nebo DB.

**Chyby a meze:** Hash nemá slib trvalé jedinečnosti nebo stability mezi běhy; kolize se neinterpretují jako rovnost.

**Volající a návaznosti:** Hash kolekce podle standardního kontraktu; není zde vlastní persistence hashů.

**Čas a souběh:** Vypočteno při čtení getteru, ne ukládaná změnová verze.

**Konkrétní příklad — NOT_EXECUTED:** Dvě synteticky stejné rady používají stejné hodnotové složky pro hash; výstup se neukládá jako dlouhodobý klíč události.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-5ac223bb163a3c92"></a>
### `UpozorneniKorekce.toString`

**ID:** `SYMBOL-5ac223bb163a3c92` · **Druh:** `method` · **Umístění:** `mobile/lib/core/utils/upozorneni_korekce.dart:77`–`77`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
String toString();
```

**Účel:** Vytvoří diagnostický text objektu.

**Vstupy:** kodText,jidloV,iobU.

**Výsledek:** String UpozorneniKorekce(kód, čas, hodnota).

**Postup a invarianty:** Interpoluje všechny tři složky; není lokalizovaný text rady pro uživatele.

**Vedlejší účinky:** Pouze čistá hodnota v paměti; žádná změna dávky, IOB, cíle, alarmu nebo DB.

**Chyby a meze:** Pole nemaskuje a nevytváří bezpečný exportní formát. U null vypíše null, žádné náhradní klinické vysvětlení.

**Volající a návaznosti:** Běžná diagnostická reprezentace; konkrétní log tohoto objektu není prohlášen jako vykonaný.

**Čas a souběh:** Bez timeru a změn stavu.

**Konkrétní příklad — NOT_EXECUTED:** Pro syntetické n2 bez dalších údajů je text diagnosticky UpozorneniKorekce(N2, null, null), nikoli česká rada o korekci.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-b24f55bb9aa597a5"></a>
### `_konecne`

**ID:** `SYMBOL-b24f55bb9aa597a5` · **Druh:** `function` · **Umístění:** `mobile/lib/core/utils/upozorneni_korekce.dart:86`–`86`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
bool _konecne(double? x);
```

**Účel:** Zkontroluje přítomné konečné double pro podmínky.

**Vstupy:** double? x.

**Výsledek:** True pouze pro nenull a finite hodnotu.

**Postup a invarianty:** Krátké x!=null && x.isFinite; nula je konečná a není zaměněná za chybějící údaj.

**Vedlejší účinky:** Pouze čistá hodnota v paměti; žádná změna dávky, IOB, cíle, alarmu nebo DB.

**Chyby a meze:** Neprovádí check kladnosti nebo rozsahu; záporné finite hodnoty také projdou tímto pomocníkem.

**Volající a návaznosti:** Čistý producent pro CGM,cíl,rychlost a IOB.

**Čas a souběh:** Synchronous, bez hodin nebo cache.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická 0.0 projde, null/NaN/infinity neprojdou; záporná rychlost může být konečná a později splnit N2.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-2ef8a9f5b114f91f"></a>
### `zaokrouhliIobProText`

**ID:** `SYMBOL-2ef8a9f5b114f91f` · **Druh:** `function` · **Umístění:** `mobile/lib/core/utils/upozorneni_korekce.dart:91`–`91`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
double zaokrouhliIobProText(double iob);
```

**Účel:** Připraví IOB pro informativní text na desetinu U.

**Vstupy:** double iob bez nullable nebo vlastní finite/range brány.

**Výsledek:** double z výrazu (iob*10+0.5).floorToDouble()/10.

**Postup a invarianty:** Doslovný floor po přičtení poloviny, nikoli toStringAsFixed nebo roundToDouble. Běžná N3 větev jej volá až pro finite vstup >=0.5.

**Vedlejší účinky:** Pouze čistá hodnota v paměti; žádná změna dávky, IOB, cíle, alarmu nebo DB.

**Chyby a meze:** Samostatně neomezuje záporné či nonfinite hodnoty a znovu neověřuje výsledek po overflow. FloorToDouble pro nonfinite vrací hodnotu; nezaměňovat za int floor s UnsupportedError.

**Volající a návaznosti:** upozorneniKorekce N3; stejné znění vzorce už pokrývá CALC-CORRECTION-INFORMATION-WARNINGS, bez nového pravidla či důkazu paritního testu.

**Čas a souběh:** Čistý číselný helper bez změny zdrojového iob nebo dávky.

**Konkrétní příklad — NOT_EXECUTED:** Ručně odvozené 1.25 U dává 1.3 U; -1.25 dává -1.2, takže helper není obecným zaokrouhlením záporných půlek od nuly.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-c5346028c21f7fc4"></a>
### `upozorneniKorekce`

**ID:** `SYMBOL-c5346028c21f7fc4` · **Druh:** `function` · **Umístění:** `mobile/lib/core/utils/upozorneni_korekce.dart:94`–`128`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
List<UpozorneniKorekce> upozorneniKorekce({required double? cgm, required double? korekcniCil, required double? rychlost, required DateTime? posledniJidlo, required double? iob, required DateTime now});
```

**Účel:** Vytvoří nezávislé informační položky N2,N1,N3 z hotových vstupů.

**Vstupy:** Required named nullable double cgm,korekcniCil,rychlost,iob; DateTime? posledniJidlo; required DateTime now. Konstanty: 30/180 min, rychlost −0.03 mmol/l/min, IOB 0.5 U.

**Výsledek:** `List<UpozorneniKorekce>` o 0–3 položkách ve fixním pořadí N2,N1,N3. Při základní bráně const[], jinak nový měnitelný out.

**Postup a invarianty:** Konečné CGM a cíl, poté přísně vyšší CGM než cíl. Nezávisle konečná rychlost nižší než −0.03 mmol/l/min vytvoří N2; nenull posledniJidlo s věkem počítaným z mikrosekund v intervalu 30 až 180 min včetně vytvoří N1; konečný IOB nejméně 0.5 U vytvoří N3 s pomocníkem pro text. Podmínky se nevylučují.

**Vedlejší účinky:** Pouze čistá hodnota v paměti; žádná změna dávky, IOB, cíle, alarmu nebo DB.

**Chyby a meze:** Žádný vlastní catch, kontrola stáří CGM, stav návrhu, přítomnost bolusu k jídlu nebo UI vypínač. Chybějící větev se neukáže, není známou nulou. Prahy jsou projektová heuristika, nikoli zde ověřená odborná norma.

**Volající a návaznosti:** Dashboard předá aktuální stav přes vlastní freshness/target/lastMeal wrapper; serverové odpovědi používají jinou již přijatou cestu. Box řídí vlastní skrytí a nastavení.

**Čas a souběh:** Používá explicitní now a rozdíl časů, nečte hodiny. Nemá timer nebo expiraci; nový seznam vzniká až při dalším volání.

**Pole a konstanty pod vlastníkem:**

- `kUpozorneniN1OdMin`: `double` = `30`. Top-level konstanta seskupená dokumentačně; nejde o další funkci.
- `kUpozorneniN1DoMin`: `double` = `180`. Top-level konstanta seskupená dokumentačně; nejde o další funkci.
- `kUpozorneniN2Rychlost`: `double` = `-0.03`. Top-level konstanta seskupená dokumentačně; nejde o další funkci.
- `kUpozorneniN3IobU`: `double` = `0.5`. Top-level konstanta seskupená dokumentačně; nejde o další funkci.

**Konkrétní příklad — NOT_EXECUTED:** Ručně při CGM nad cílem, rychlosti přesně −0.03, jídle před 30 min a IOB 0.5 vzniknou N1,N3; N2 přesná rovnost nespustí.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-0d1bea615171b30e"></a>
### `korekcniCilProUpozorneni`

**ID:** `SYMBOL-0d1bea615171b30e` · **Druh:** `function` · **Umístění:** `mobile/lib/core/utils/upozorneni_korekce.dart:134`–`143`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
double korekcniCilProUpozorneni({required double? korekcniCilProfil, required double targetLow, required double targetHigh});
```

**Účel:** Vybere lokální cíl pro informační upozornění dashboardu.

**Vstupy:** Nullable double korekcniCilProfil; required double targetLow a targetHigh v mmol/l.

**Výsledek:** double zaokrouhlený výrazem na desetinu; nemusí být konečný nebo klinicky vhodný.

**Postup a invarianty:** Je-li profil nenull a finite, použije (profil*10).roundToDouble()/10; jinak (((low+high)/2)*10).roundToDouble()/10. Neprovádí mg/dL healing, volbu cíle dávky ani zápis do profilu.

**Vedlejší účinky:** Pouze čistá hodnota v paměti; žádná změna dávky, IOB, cíle, alarmu nebo DB.

**Chyby a meze:** Fallback nehlídá finite/order/rozsah mezí. Profil0 nebo záporný je finite a může být vybrán. Nonfinite výsledek nepřezkoumá; následný upozorneniKorekce má vlastní finite bránu.

**Volající a návaznosti:** Pouze bounded dashboard warning wrapper; distinct CALC-CORRECTION-WARNING-TARGET proti stored target healing.

**Čas a souběh:** Bez I/O, hodin, cache a souběžného stavu. RoundToDouble používá Dart kontrakt, ties od nuly; nejde o klinické stanovení cíle.

**Konkrétní příklad — NOT_EXECUTED:** Při syntetickém finite profilu 5.2 a mezích 4/8 vybere 5.2; při profilu null použije střed 6.0. Nejde o doporučení takové hodnoty.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-8a5329f46999ad43"></a>
### `posledniJidloDo`

**ID:** `SYMBOL-8a5329f46999ad43` · **Druh:** `function` · **Umístění:** `mobile/lib/core/utils/upozorneni_korekce.dart:146`–`153`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
DateTime? posledniJidloDo(Iterable<DateTime> casyJidel, DateTime now);
```

**Účel:** Najde nejnovější předaný čas, který není po now.

**Vstupy:** `Iterable<DateTime>` casyJidel v libovolném pořadí a DateTime now.

**Výsledek:** DateTime? max z přípustných vstupů, nebo null; vrací původní čas, žádný nový timestamp.

**Postup a invarianty:** Sekvenční scan: budoucí t přeskočí, první přípustný vezme, další jen pokud isAfter(best). Rovnost s now je přípustná, shodné časy nahrazeny nejsou.

**Vedlejší účinky:** Pouze čistá hodnota v paměti; žádná změna dávky, IOB, cíle, alarmu nebo DB.

**Chyby a meze:** Samo nezná smazání, user/server ani věkový limit30–180min. To, že se helper jmenuje jídlo, nefiltruje žádné entity. Chyba lazy Iterable propaguje.

**Volající a návaznosti:** Dashboard předem vyřadí m.isDeleted a předá eventTime recentMeals; N1 věk posoudí až další producent.

**Čas a souběh:** Žádné vlastní DateTime.now, převod na UTC/local nebo ukládání. Neřadí a nemění vstupní kolekci.

**Konkrétní příklad — NOT_EXECUTED:** Ze syntetických časů now−5min, now+1min a now vybere now; prázdný vstup nebo pouze budoucí časy vede k null.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-41d513b31789629b"></a>
### `IOBPoint`

**ID:** `SYMBOL-41d513b31789629b` · **Druh:** `class` · **Umístění:** `mobile/lib/data/models/iob_point.dart:3`–`23`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
class IOBPoint
```

**Účel:** Přenáší jeden serverový bod časové osy IOB.

**Vstupy:** Čtyři final pole: DateTime timestamp, double iobValue, nullable double cgmValue a nullable int activeDoses.

**Výsledek:** Datový objekt; sám není graf, výpočet IOB ani potvrzení aktuální glykémie.

**Postup a invarianty:** Konstruktor přijme hotová pole, factory je dekóduje. Polím nepřidává status dostupnosti, zdroj dávky nebo vlastníka účtu.

**Vedlejší účinky:** Pouze hodnota nebo strom zobrazení; nemění dávku, IOB ani nastavení.

**Chyby a meze:** Žádná kontrola kladnosti/konečnosti hodnot, věku bodu či návaznosti časů. Null u volitelných polí je jiný stav než 0.

**Volající a návaznosti:** IOBTimelineService.getTimeline mapování; aktivní mobilní čtenář této osy nebyl nalezen.

**Čas a souběh:** Timestamp je čas konkrétního bodu, nikoli čas HTTP načtení. Konstruktor ho nepřevádí, factory ano.

**Pole a konstanty pod vlastníkem:**

- `timestamp`: `DateTime`. Čas serverového bodu; factory převádí na local.
- `iobValue`: `double`. Předaná hodnota IOB v U, bez lokálního výpočtu.
- `cgmValue`: `double?`. Doprovodná serverová hodnota CGM; nullable, bez vlastní jednotkové konverze.
- `activeDoses`: `int?`. Předaný počet aktivních dávek, null není0.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický bod s iobValue=0.0, cgmValue=null a activeDoses=null má známé nulové IOB a neznámou doprovodnou glykémii i počet; neznamená to živé měření.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-1fe3f646cb2dbdab"></a>
### `IOBPoint.new`

**ID:** `SYMBOL-1fe3f646cb2dbdab` · **Druh:** `constructor` · **Umístění:** `mobile/lib/data/models/iob_point.dart:9`–`14`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
const IOBPoint({required DateTime timestamp, required double iobValue, double? cgmValue, int? activeDoses});
```

**Doslovný konstruktorový zápis ve zdroji:**

```dart
const IOBPoint({
    required this.timestamp,
    required this.iobValue,
    this.cgmValue,
    this.activeDoses,
  });
```

**Účel:** Sestaví bod z již typovaných hodnot.

**Vstupy:** Required DateTime timestamp a double iobValue; optional double? cgmValue a int? activeDoses, oba default null.

**Výsledek:** Const-capable IOBPoint s předanými final poli.

**Postup a invarianty:** Přiřadí pole bez převodů, validátorů a doplnění implicitních hodnot.

**Vedlejší účinky:** Pouze hodnota nebo strom zobrazení; nemění dávku, IOB ani nastavení.

**Chyby a meze:** Přímý konstruktor neodmítá negative/nonfinite iobValue ani budoucí timestamp; typový kontrakt není klinické ověření.

**Volající a návaznosti:** Factory IOBPoint.fromJson; jiný current mobilní caller mimo službu nebyl nalezen.

**Čas a souběh:** Nepoužívá hodiny nebo timer a nevolá toLocal při přímém vytvoření.

**Konkrétní příklad — NOT_EXECUTED:** Přímé vytvoření se syntetickým UTC timestampem ho ponechá UTC; local převod patří factory, ne tomuto konstruktoru.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-89ab0ff3e92a31c4"></a>
### `IOBPoint.fromJson`

**ID:** `SYMBOL-89ab0ff3e92a31c4` · **Druh:** `constructor` · **Umístění:** `mobile/lib/data/models/iob_point.dart:16`–`22`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
factory IOBPoint.fromJson(Map<String, dynamic> j);
```

**Účel:** Převede typovaný JSON map na jeden bod.

**Vstupy:** `Map<String,dynamic>` s povinným String timestamp a num iob_value; nullable num cgm_value a int active_doses.

**Výsledek:** IOBPoint; chybějící volitelná pole zůstanou null, čísla IOB/CGM se převedou na double.

**Postup a invarianty:** DateTime.parse(timestamp).toLocal(); iob_value as num.toDouble; cgm_value jen při nenull as num.toDouble; active_doses as int?. Nepoužije default IOB0 a neignoruje neplatné povinné pole.

**Vedlejší účinky:** Pouze hodnota nebo strom zobrazení; nemění dávku, IOB ani nastavení.

**Chyby a meze:** Bez catch: type cast nebo parse chyba propaguje. active_doses=1.0 není zde tolerovaný int, nečíselná CGM není potichu null. Obsah nehlídá finite, rozsah ani pořadí.

**Volající a návaznosti:** Map callback getTimeline; jeho vnější catch při chybě zahodí celý načtený seznam.

**Čas a souběh:** Na rozdíl od přímého konstruktoru vždy volá toLocal na parseovaném čase; chybějící časová zóna ve vstupu není tímto kódem doplněna jako explicitní UTC.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický JSON s iob_value=0 a chybějícím cgm_value vytvoří iobValue 0.0 a cgmValue=null. Chybějící timestamp místo toho vyvolá chybu, žádný nový čas se nedosadí.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-ddc3de9eff94ed48"></a>
### `IobParametryNenacteneNote`

**ID:** `SYMBOL-ddc3de9eff94ed48` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/widgets/iob_parametry_nenactene_note.dart:20`–`53`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
class IobParametryNenacteneNote extends StatelessWidget
```

**Účel:** Zviditelní současný stav nenačtených parametrů IOB.

**Vstupy:** BuildContext, key a static IobCalculator.parametryNactene/zmenaParametru; česká fallback konstanta.

**Výsledek:** StatelessWidget s vlastní build cestou; při načtených parametrech nic viditelného.

**Postup a invarianty:** Nevyhodnocuje IOB nebo síť. Stav je aktuální _aktivni!=null v tomto isolate, včetně načtené cache a možnosti pozdějšího resetu účtu. Výklad není historické tvrzení nikdy se nenačetly.

**Vedlejší účinky:** Pouze hodnota nebo strom zobrazení; nemění dávku, IOB ani nastavení.

**Chyby a meze:** Není alarm, diagnostika chyby serveru, kontrola čerstvosti CGM nebo potvrzení správnosti parametrů. Bez lokalizací má českou zálohu.

**Volající a návaznosti:** Dvě místa v MealInsightCard a samostatná KorekcePage; odlišný dashboard indikátor předává jiný owner.

**Čas a souběh:** Obnovu řídí ValueListenableBuilder; widget nemá timer, network refresh nebo vlastní account listener.

**Pole a konstanty pod vlastníkem:**

- `kIobParametryNenacteneCs`: `String` = `"Parametry aktivního inzulinu nejsou načtené ze serveru — počítá se s dřívějšími hodnotami."`. Top-level konstanta seskupená dokumentačně; nejde o další funkci.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický reset načtených parametrů zpět na null může poznámku znovu zobrazit; předchozí úspěšné načtení tomu nebrání.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-52bf60bdac0ecb60"></a>
### `IobParametryNenacteneNote.new`

**ID:** `SYMBOL-52bf60bdac0ecb60` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/widgets/iob_parametry_nenactene_note.dart:21`–`21`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
const IobParametryNenacteneNote({Key? key});
```

**Doslovný konstruktorový zápis ve zdroji:**

```dart
const IobParametryNenacteneNote({super.key});
```

**Účel:** Vytvoří poznámku s nepovinným Flutter klíčem.

**Vstupy:** Key? key přes super.key; jiná data nejsou konstruktorovým vstupem.

**Výsledek:** Const-capable widget; stav parametrů se přečte až při build/builder.

**Postup a invarianty:** Předá key předku, neukládá snapshot načtenosti a nepřihlašuje ručně listener.

**Vedlejší účinky:** Pouze hodnota nebo strom zobrazení; nemění dávku, IOB ani nastavení.

**Chyby a meze:** Bez vlastní validace nebo síťové operace.

**Volající a návaznosti:** MealInsightCard a KorekcePage vytvářejí const instance.

**Čas a souběh:** Const instance nefixuje stav načtenosti: vnořený builder dál sleduje notifier.

**Konkrétní příklad — NOT_EXECUTED:** Const widget vytvořený před načtením parametrů může později vracet shrink; není potřeba nový datový konstruktor.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-27ffbfe9dd4cac3f"></a>
### `IobParametryNenacteneNote.build`

**ID:** `SYMBOL-27ffbfe9dd4cac3f` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/widgets/iob_parametry_nenactene_note.dart:24`–`52`.

**Úplná typová smlouva; typy field/super formal parametrů jsou rozepsané podle polí nebo předka:**

```dart
Widget build(BuildContext context);
```

**Účel:** Zapojí reaktivní sledování změn parametrů.

**Vstupy:** BuildContext; IobCalculator.zmenaParametru jako `ValueListenable<int>`.

**Výsledek:** `ValueListenableBuilder<int>` s vlastní callback větví.

**Postup a invarianty:** Předá notifier a builder; int counter je spouštěč rebuild, samotnou podmínku čte callback z parametryNactene. Bez child optimalizace.

**Vedlejší účinky:** Pouze hodnota nebo strom zobrazení; nemění dávku, IOB ani nastavení.

**Chyby a meze:** Neprovádí network fetch ani vlastní catch pro chyby jiných podstromů.

**Volající a návaznosti:** Flutter build životní cyklus hostujícího widgetu.

**Čas a souběh:** Primární Flutter builder přečte aktuální value a přihlásí listener, při dispose ho odebere. Není zde ruční periodický odběr.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická změna counteru z 3 na 4 vyvolá rebuild podle notifieru; o zobrazení rozhoduje parametryNactene, nikoli numerický význam 4.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

<a id="symbol-b65ee7f71266e80f"></a>
### `IobParametryNenacteneNote.build.@builder:1`

**ID:** `SYMBOL-b65ee7f71266e80f` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/widgets/iob_parametry_nenactene_note.dart:27`–`50`.

**Očekávané kontextové rozhraní callbacku, bez tvrzení o typu odvozeném analyzérem:**

```dart
Widget Function(BuildContext context, int value, Widget? child)
```

**Účel:** Zobrazí text nebo prázdnou velikost podle aktuální načtenosti.

**Vstupy:** Očekávaný kontrakt Widget Function(BuildContext context,int value,Widget? child); dva poslední parametry jsou ve zdroji ignorované.

**Výsledek:** Při parametryNactene=true const SizedBox.shrink; jinak Padding/Row s cloud_off_outlined a textem.

**Postup a invarianty:** Text bere z AppLocalizations.of(context)?.iobParametryNenactene, jinak českou konstantu. Padding top 6, ikona 14 `gb.warn`, mezera 6 a Expanded Text s DT.font velikost 12 `gb.warn`; klíč b7_iob_parametry_nenactene_note.

**Vedlejší účinky:** Pouze hodnota nebo strom zobrazení; nemění dávku, IOB ani nastavení.

**Chyby a meze:** Chybějící lokalizace nevede přes non-null assertion; fallback je český. Větev neověřuje proč parametry nejsou načtené a nenabízí retry ani tap.

**Volající a návaznosti:** Pouze ValueListenableBuilder v build poznámky.

**Čas a souběh:** Synchronní přestavba podle aktuálního static stavu, bez timeoutu nebo počítání stáří cache.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický context bez lokalizací a parametryNactene=false zobrazí českou zálohu; při true nevykreslí ani ikonu.

**Souvislosti:** [datové hranice a odlišná pravidla](../../technika/iob-casova-osa-a-upozorneni.md).

