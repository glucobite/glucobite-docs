# Dexcom Share: přímé čtení na pozadí

[Reference](../README.md) · [Datový tok a meze](../../technika/dexcom-prime-cteni-na-pozadi.md) · [Používání](../../uzivatel/dexcom.md)

Původní ruční reference 36 jednotek je datovaná 4. listopadu 2026. Níže uvedená úzká revize z 5. listopadu mění dvě přihlašovací větve a doplňuje jednu skutečnou metodu `spustitOdklad`; ostatní karty si ponechávají původní posudky. Nový kód HTTP 429 patří do skupiny konstant, není další funkcí. Zdrojový výklad není vykonaný průchod telefonu.

## Vlastnictví polí a konstant

| Vlastník | Pole/skupina | Význam a jednotky |
|---|---|---|
| DexcomUdajePozadi | uzivatel, heslo, oblast | Finální řetězce; citlivé údaje v paměti. Klíč session tvoří region a jméno, nikoli heslo. |
| DexcomPozadiVysledek | cteni, kod, pocitatJakoChybu | Seznam map, nullable kód a bool čítače. Seznam není hluboce neměnný. |
| DexcomPozadiVysledek | bezUdaju | Konstantní konfigurační stav. Produkční nactiUdaje vrací null a caller zkusí jiné cesty. |
| DexcomOdklad | zakladniOdklad, maxOdklad | Duration 5 a 30 minut; vlastní implementované výchozí hodnoty. |
| DexcomPozadiKlient | katalog kódů a prefixHttp | Bez údajů, odmítnutí, zámek, odklad, síť, bez dat, parse, změna účtu, relace, obecná výjimka a HTTP prefix. Nová konstanta `kodPrilisCasto = dexcom_429` samostatně označuje příliš časté přihlašování. |
| DexcomPozadiKlient | zdroj | dexcom_share; společný zdroj alarmové brány telefonu a serveru. |
| DexcomPozadiKlient | maxPrihlaseniZaCyklus, maxCteniZaCyklus | 1 login a 2 čtení na jedno nacti, nikoli globální atomický limit. |
| DexcomPozadiKlient | limitPozadavku | 10 sekund na jednotlivý HTTP await, ne celý cyklus. |
| DexcomPozadiKlient | oknoMinut, maxBodu | Query 60 min a maxCount 12; parser sám počet neomezuje. |
| DexcomPozadiKlient | hosty/basePath/applicationId/invalidId/hlavicky/accountIdRe | Pevné Share hosty, cesty API, veřejný aplikační identifikátor, nulový ID sentinel, hlavičky a rozpoznání tvaru Account ID. |
| DexcomPozadiKlient | _session, _sessionKlic | Paměť pouze daného izolátu; ne prefs nebo trezor. |

<a id="symbol-e188217f3ccc5d85"></a>
## `DexcomUdajePozadi`

Identita `SYMBOL-e188217f3ccc5d85`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:54`.

```dart
class DexcomUdajePozadi
```

**Účel.** Nese místně načtené přihlašovací údaje Share pro přímé pozadí.

**Vstupy a jednotky.** uzivatel:String,heslo:String,oblast:String; všechny požadované.

**Výsledek.** Objekt s finálními řetězci a odvozeným klíčem relace.

**Postup.** Pole pouze uchovává; region nevaliduje a heslo netrimuje.

**Vedlejší účinky.** Obsahuje citlivé řetězce v paměti; sám nemá I/O.

**Chyby a meze.** Nevynucuje neprázdnost; kontrola patří nactiUdaje.

**Volající a návaznosti.** nactiUdaje vytváří, nacti/_prihlasit používají.

**Čas a souběh.** Objekt sám nečte hodiny ani úložiště a nemění se přes vlastní metody; jeho pole nejsou globální session ani zámek izolátů.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-586465e414a6bca5"></a>
## `DexcomUdajePozadi.new`

Identita `SYMBOL-586465e414a6bca5`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:55`.

```dart
const DexcomUdajePozadi({required String uzivatel, required String heslo, required String oblast})
```

**Účel.** Vytvoří nosič tří údajů beze změny hodnot.

**Vstupy a jednotky.** Tři požadované řetězce.

**Výsledek.** Nový objekt DexcomUdajePozadi.

**Postup.** Přiřadí finální pole.

**Vedlejší účinky.** Jen paměť objektu.

**Chyby a meze.** Bez vlastního ověření účtu, hesla nebo oblasti.

**Volající a návaznosti.** nactiUdaje a explicitní testovací konstrukce.

**Čas a souběh.** Synchronní const inicializace; nečeká na I/O a nezakládá časovač nebo session.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-4638806de338ca56"></a>
## `DexcomUdajePozadi.klicRelace`

Identita `SYMBOL-4638806de338ca56`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:68`.

```dart
String get klicRelace
```

**Účel.** Určí paměťový klíč session podle oblasti a jména.

**Vstupy a jednotky.** oblast a uzivatel; heslo se nepoužije.

**Výsledek.** Řetězec oblast|uzivatel.

**Postup.** Interpolace se znakem | bez hashování a normalizace.

**Vedlejší účinky.** Žádné I/O; výsledný řetězec obsahuje jméno, není určen do logu.

**Chyby a meze.** Změna samotného hesla klíč nezmění; neověřuje vzdálenou platnost session.

**Volající a návaznosti.** nacti a debugMaRelaci.

**Čas a souběh.** Synchronní odvození z aktuálních finálních polí; nečte hodiny, expiraci ani cache jiného izolátu.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-bdca4002ae737b88"></a>
## `DexcomUdajePozadi.toString`

Identita `SYMBOL-bdca4002ae737b88`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:71`.

```dart
String toString()
```

**Účel.** Poskytne text nosiče bez jména a hesla.

**Vstupy a jednotky.** Pole oblast.

**Výsledek.** DexcomUdajePozadi(oblast: ...).

**Postup.** Formátuje pouze region.

**Vedlejší účinky.** Vrácený text; nic sám neloguje.

**Chyby a meze.** Není globální sanitizací všech loggerů nebo veřejných polí objektu.

**Volající a návaznosti.** Běžné převody objektu na String.

**Čas a souběh.** Synchronní formátování bez hodin a I/O; samo text nezapisuje do logu.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-46d69e3624c00fe9"></a>
## `DexcomPozadiVysledek`

Identita `SYMBOL-46d69e3624c00fe9`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:76`.

```dart
class DexcomPozadiVysledek
```

**Účel.** Oddělí čtení od chybového kódu a od rozhodnutí zvyšovat čítač selhání.

**Vstupy a jednotky.** cteni:List&lt;Map&lt;String,dynamic&gt;&gt;,kod:String?,pocitatJakoChybu:bool.

**Výsledek.** Výsledkový objekt s odvozeným uspech/odmitnuto.

**Postup.** Úspěch vyžaduje null kód a neprázdný seznam; odmítnutí porovnává dva kódy.

**Vedlejší účinky.** Final chrání referenci seznamu, ne jeho obsah; hluboká neměnnost se nevynucuje.

**Chyby a meze.** Konstruktory samy nevalidují strukturu bodů ani čerstvost.

**Volající a návaznosti.** nacti/_precist, background nactiDexcomPrimo/zapisStavDexcomuPrimo.

**Čas a souběh.** Objekt nenese čas přijetí ani zámek; final reference seznamu nebrání pozdější změně jeho obsahu.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-65bf1a1ea5df2945"></a>
## `DexcomPozadiVysledek._`

Identita `SYMBOL-65bf1a1ea5df2945`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:77`.

```dart
const DexcomPozadiVysledek._({required List<Map<String,dynamic>> cteni, String? kod, bool pocitatJakoChybu=true})
```

**Účel.** Společně uloží pole výsledku.

**Vstupy a jednotky.** Seznam, volitelný kód a příznak výchozí true.

**Výsledek.** Objekt bez kopie seznamu.

**Postup.** Inicializuje finální reference.

**Vedlejší účinky.** Pouze paměť.

**Chyby a meze.** Sám nezaručuje invariant úspěchu.

**Volající a návaznosti.** Pojmenované konstruktory ok a chyba.

**Čas a souběh.** Synchronní uložení referencí bez hodin, kopie seznamu nebo čekání.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-c59592a1669199a8"></a>
## `DexcomPozadiVysledek.ok`

Identita `SYMBOL-c59592a1669199a8`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:83`.

```dart
const DexcomPozadiVysledek.ok(List<Map<String,dynamic>> cteni)
```

**Účel.** Vytvoří bezkódový výsledek se zadanými body.

**Vstupy a jednotky.** Seznam bodů předaný referencí.

**Výsledek.** kod=null; pocitatJakoChybu=true; seznam zachován.

**Postup.** Deleguje do soukromého konstruktoru.

**Vedlejší účinky.** Nekopíruje ani nezamyká seznam.

**Chyby a meze.** Prázdný předaný seznam má uspech=false i přes jméno ok.

**Volající a návaznosti.** _precist po neprázdném parsování.

**Čas a souběh.** Synchronní delegace konstruktoru; nevytváří časovou záruku čerstvosti předaných bodů.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-fb6f2f788ee7022e"></a>
## `DexcomPozadiVysledek.chyba`

Identita `SYMBOL-fb6f2f788ee7022e`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:86`.

```dart
const DexcomPozadiVysledek.chyba(String kod,{bool pocitatJakoChybu=true})
```

**Účel.** Vytvoří stav s prázdným seznamem a kódem.

**Vstupy a jednotky.** Libovolný String kód; volitelný příznak čítače.

**Výsledek.** Konstantní prázdné cteni, daný kód/flag.

**Postup.** Deleguje s prázdným seznamem.

**Vedlejší účinky.** Jen paměť.

**Chyby a meze.** Neověřuje členství kódu v katalogu.

**Volající a návaznosti.** Klientské chyby, bezUdaju a background ochranný catch.

**Čas a souběh.** Synchronní delegace s prázdným konstantním seznamem; nezapisuje čas chyby ani čítač odmítnutí.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-f82deb9ffadee869"></a>
## `DexcomPozadiVysledek.uspech`

Identita `SYMBOL-f82deb9ffadee869`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:107`.

```dart
bool get uspech
```

**Účel.** Pozná neprázdný bezkódový výsledek.

**Vstupy a jednotky.** Aktuální kod a obsah cteni.

**Výsledek.** True právě pro kod==null a cteni.isNotEmpty.

**Postup.** Booleovská konjunkce.

**Vedlejší účinky.** Bez I/O.

**Chyby a meze.** Neověřuje stáří, zdroj ani strukturu bodů.

**Volající a návaznosti.** nactiDexcomPrimo a zapisStavDexcomuPrimo.

**Čas a souběh.** Synchronní kontrola současného obsahu seznamu; nečte hodiny a výsledek se může změnit po změně seznamu.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-1c842fad169fe4c0"></a>
## `DexcomPozadiVysledek.odmitnuto`

Identita `SYMBOL-1c842fad169fe4c0`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:113`.

```dart
bool get odmitnuto
```

**Účel.** Rozliší odmítnutí údajů nebo přihlašovací zámek od sítě a jiných chyb.

**Vstupy a jednotky.** kod.

**Výsledek.** True pro dexcom_odmitnuto nebo dexcom_zamek.

**Postup.** Dvě přesná porovnání kódů.

**Vedlejší účinky.** Bez I/O.

**Chyby a meze.** `dexcom_http_429` z čtení není tímto getterem zámek. Nezměněné tělo getteru od 5. listopadu také nezahrnuje nový přihlašovací kód `dexcom_429`. Ten může spustit odklad, aniž by getter hlásil odmítnuté údaje.

**Volající a návaznosti.** zapisStavDexcomuPrimo.

**Čas a souběh.** Synchronní porovnání kódu; čas a délku odkladu ukládá až samostatná přihlašovací větev.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-f2276aee57007781"></a>
## `DexcomOdklad`

Identita `SYMBOL-f2276aee57007781`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:124`.

```dart
class DexcomOdklad
```

**Účel.** Spravuje best-effort odklad nového přihlášení sdílený pozadím a popředím.

**Vstupy a jednotky.** Počet odmítnutí, čas epoch ms, SharedPreferences.

**Výsledek.** Statické metody a konstanty5/30 min.

**Postup.** Exponenciální doba, kontrola času, zápis dvou klíčů a jejich reset.

**Vedlejší účinky.** Zápisy do prefs; klíče nemají příponu účtu/regionu.

**Chyby a meze.** Není atomický globální zámek ani prokázaný limit všech cloudových čtenářů.

**Volající a návaznosti.** Přihlašovací closure pozadí a DexcomShareService._tryAutoRelogin/connect.

**Čas a souběh.** Odklad se počítá z epoch ms a počtu v prefs; metody netvoří atomický zámek napříč izoláty a samy neplánují probuzení.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-9ba7018987c4f04f"></a>
## `DexcomOdklad._`

Identita `SYMBOL-9ba7018987c4f04f`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:125`.

```dart
const DexcomOdklad._()
```

**Účel.** Uzavírá konstrukci statického jmenného prostoru.

**Vstupy a jednotky.** Bez parametrů.

**Výsledek.** Soukromá konstrukce bez runtime instance doložené voláním.

**Postup.** Prázdný soukromý const konstruktor.

**Vedlejší účinky.** Bez I/O.

**Chyby a meze.** Neinstaluje timer ani singleton.

**Volající a návaznosti.** Metody se používají staticky.

**Čas a souběh.** Prázdný synchronní const konstruktor; žádný timer ani sdílená runtime instance se tím nezakládá.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-81814a35d3dafff4"></a>
## `DexcomOdklad.delka`

Identita `SYMBOL-81814a35d3dafff4`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:136`.

```dart
static Duration delka(int pocet)
```

**Účel.** Spočte odklad podle počtu po sobě zapsaných odmítnutí.

**Vstupy a jednotky.** pocet:int; výsledek Duration v ms/min.

**Výsledek.** &lt;=0:0;1:5 min;2:10 min;3:20 min;&gt;=4:30 min.

**Postup.** Základ5 min násobí2 a ořízne na30 min.

**Vedlejší účinky.** Čistý výpočet.

**Chyby a meze.** Nejde o individuálně schválenou zdravotní mez ani časovač.

**Volající a návaznosti.** jeVOdkladu; testovací seam.

**Čas a souběh.** Čistý synchronní výpočet Duration: 5/10/20/30 minut; žádné čtení hodin, prefs ani skutečné čekání.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-d8f01f3206cee00e"></a>
## `DexcomOdklad.jeVOdkladu`

Identita `SYMBOL-d8f01f3206cee00e`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:148`.

```dart
static bool jeVOdkladu(SharedPreferences prefs,DateTime ted)
```

**Účel.** Rozhodne, zda předané prefs právě brání novému loginu.

**Vstupy a jednotky.** dexcomOdmitnutoAt epoch ms,pocet default0,ted.

**Výsledek.** True jen at existuje,pocet&gt;0,at&lt;=ted a ted&lt;at+delka.

**Postup.** Čte klíče, vypočte konec; budoucí at dočasně ignoruje.

**Vedlejší účinky.** Prefs čte, neresetuje je a sama je nereloaduje.

**Chyby a meze.** Chyba čtení vrací false; rovnost konce už odklad neudržuje.

**Volající a návaznosti.** nacti.prihlas a jeVOdkladuTed.

**Čas a souběh.** Použije předaný ted; aktivní je pouze at<=ted<konec. Sama prefs nereloaduje, nečeká do konce a nekombinuje čtení se zápisem atomicky.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-d323e4d5bbde6fbd"></a>
## `DexcomOdklad.jeVOdkladuTed`

Identita `SYMBOL-d323e4d5bbde6fbd`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:164`.

```dart
static Future<bool> jeVOdkladuTed()
```

**Účel.** Pro popředí posoudí sdílený odklad po obnovení prefs.

**Vstupy a jednotky.** SharedPreferences.getInstance/reload a DateTime.now.

**Výsledek.** Future&lt;bool&gt;; při chybě false.

**Postup.** Získá a reloaduje prefs, deleguje.

**Vedlejší účinky.** Čtení prefs a hodin; bez čekacího timeru.

**Chyby a meze.** Vlastní catch nedovolí chybě úložiště blokovat login.

**Volající a návaznosti.** Foreground _tryAutoRelogin.

**Čas a souběh.** Po await getInstance a reload použije skutečné DateTime.now. Během těchto await může jiný izolát prefs změnit; nejde o rezervaci loginu.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-2790ecbe7f420ce5"></a>
## `DexcomOdklad.zaznamenejOdmitnuti`

Identita `SYMBOL-2790ecbe7f420ce5`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:175`.

```dart
static Future<void> zaznamenejOdmitnuti(SharedPreferences prefs,DateTime ted)
```

**Účel.** Přičte odmítnutí a uloží jeho čas pro další login.

**Vstupy a jednotky.** Předaný čas a dosavadní pocet default0.

**Výsledek.** Future&lt;void&gt;, bez potvrzení úspěšného zápisu.

**Postup.** Read-modify-write pocet+1, potom epoch ms do druhého klíče.

**Vedlejší účinky.** Dva oddělené zápisy prefs; žádný atomický účetní zámek.

**Chyby a meze.** Chyby i bool výsledky zápisů se nepropagují; může zůstat částečný stav.

**Volající a návaznosti.** Původní tělo zapisovače se nemění. Větev `nacti.prihlas` od 5. listopadu používá `spustitOdklad`, takže jej volá pro `kodOdmitnuto`, `kodZamek` i nový `kodPrilisCasto`. Jde o novou návaznost, nikoli opakování přezkumu zápisů uložených předvoleb.

**Čas a souběh.** Čas je předaný ted v epoch ms. Mezi dvěma await zápisy se může vložit jiný writer; inkrement i pár počet/čas nejsou transakční.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-9f1e2f355f68bc15"></a>
## `DexcomOdklad.vynuluj`

Identita `SYMBOL-9f1e2f355f68bc15`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:190`.

```dart
static Future<void> vynuluj(SharedPreferences prefs)
```

**Účel.** Pokusí se odstranit oba klíče sdíleného odkladu.

**Vstupy a jednotky.** Předané prefs.

**Výsledek.** Future&lt;void&gt;, bez potvrzení resetu.

**Postup.** Při nenull getInt odstraní počet a potom čas.

**Vedlejší účinky.** Zápisy/remove prefs.

**Chyby a meze.** Catch tlumí selhání; reset nemusí být úplný ani atomický.

**Volající a návaznosti.** Úspěšný background login a vynulujTed.

**Čas a souběh.** Dvě podmíněná remove await bez transakce; nečte hodiny a při chybě může odstranit jen část odkladu.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-686911edc1160fb1"></a>
## `DexcomOdklad.vynulujTed`

Identita `SYMBOL-686911edc1160fb1`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:202`.

```dart
static Future<void> vynulujTed()
```

**Účel.** Zpřístupní reset bez předání prefs z foreground služby.

**Vstupy a jednotky.** SharedPreferences.getInstance; bez reload.

**Výsledek.** Future&lt;void&gt;.

**Postup.** Deleguje vynuluj v catch.

**Vedlejší účinky.** Odstranění prefs best effort; foreground volá unawaited.

**Chyby a meze.** Neprokazuje okamžité dokončení ani odstranění stavu ve všech izolátech.

**Volající a návaznosti.** DexcomShareService._tryAutoRelogin po úspěchu a connect po úspěchu.

**Čas a souběh.** Získá prefs bez explicitního reload a deleguje reset; foreground volá unawaited, takže pokračuje před potvrzením dokončení.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-1d1f34a401487ea0"></a>
## `DexcomPozadiKlient`

Identita `SYMBOL-1d1f34a401487ea0`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:212`.

```dart
class DexcomPozadiKlient
```

**Účel.** Čte Share přímo v izolátu pozadí a udržuje jeho paměťovou session.

**Vstupy a jednotky.** Udaje,prefs,http.Client,volitelné hodiny a login guard.

**Výsledek.** Výsledek s daty nebo kódem.

**Postup.** Omezené přihlášení/čtení, parser a cache; statiky jsou per izolát.

**Vedlejší účinky.** HTTP,prefs přes odklad,debugPrint runtime typů; ne DAO ani secure writes.

**Chyby a meze.** Neposkytuje globální atomic single-flight ani důkaz čerstvého alarmu.

**Volající a návaznosti.** Přímá static volání z _bgSyncCGM; žádná registrace tohoto klienta v DI.

**Čas a souběh.** Session a její klíč jsou static pouze v daném izolátu. Jedno nacti má lokální budget, nikoli sdílený single-flight všech runnerů.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-e2cb4290e485fde8"></a>
## `DexcomPozadiKlient._`

Identita `SYMBOL-e2cb4290e485fde8`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:213`.

```dart
const DexcomPozadiKlient._()
```

**Účel.** Uzavírá konstrukci statického klienta.

**Vstupy a jednotky.** Bez parametrů.

**Výsledek.** Soukromý const konstruktor.

**Postup.** Prázdná konstrukce; session je statická.

**Vedlejší účinky.** Bez I/O.

**Chyby a meze.** Nevytváří HTTP klienta ani instance GetIt.

**Volající a návaznosti.** Ve zdroji se používají statické členy.

**Čas a souběh.** Prázdný const konstruktor bez HTTP klienta a bez hodin; statická cache se spravuje jinými metodami.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-434e5ac5bf27dde5"></a>
## `DexcomPozadiKlient.debugZapomenRelaci`

Identita `SYMBOL-434e5ac5bf27dde5`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:277`.

```dart
static void debugZapomenRelaci()
```

**Účel.** Zapomene paměťovou relaci daného izolátu.

**Vstupy a jednotky.** Dvě statické proměnné.

**Výsledek.** void.

**Postup.** Nastaví session i sessionKlic na null.

**Vedlejší účinky.** Mění paměť izolátu; žádný vzdálený logout.

**Chyby a meze.** Neresetuje odklad ani secure credentials.

**Volající a návaznosti.** Testovací/diagnostický seam; produkční caller nedoložen.

**Čas a souběh.** Synchronně smaže dvě statické hodnoty daného izolátu; nepřeruší již rozběhnutý HTTP požadavek a neprovádí vzdálený logout.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-dcb19c5b6177f16d"></a>
## `DexcomPozadiKlient.debugMaRelaci`

Identita `SYMBOL-dcb19c5b6177f16d`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:284`.

```dart
static bool debugMaRelaci(DexcomUdajePozadi udaje)
```

**Účel.** Zjistí existenci cache pro region a jméno.

**Vstupy a jednotky.** Udaje a statická session.

**Výsledek.** True pro nenull session a shodný klíč.

**Postup.** Porovná pouze lokální cache.

**Vedlejší účinky.** Bez I/O.

**Chyby a meze.** Nevyhodnocuje heslo, expiraci ani úspěšné čtení.

**Volající a návaznosti.** Testovací seam.

**Čas a souběh.** Synchronně čte jen statickou cache daného izolátu; neověřuje vzdálené vypršení relace ani heslo.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-1425ea706f15a728"></a>
## `DexcomPozadiKlient.hostProOblast`

Identita `SYMBOL-1425ea706f15a728`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:289`.

```dart
static String hostProOblast(String? oblast)
```

**Účel.** Vybere pevný Share host podle přesné oblasti.

**Vstupy a jednotky.** us,jp; vše ostatní včetně null/US/ous.

**Výsledek.** us→share2.dexcom.com;jp→share.dexcom.jp;ostatní→shareous1.dexcom.com;HTTPS.

**Postup.** Switch se dvěma přesnými větvemi a defaultem.

**Vedlejší účinky.** Bez I/O.

**Chyby a meze.** Neprovádí DNS/TLS test ani normalizaci vstupu.

**Volající a návaznosti.** nacti staví base URL.

**Čas a souběh.** Synchronní čistá volba konstantního hostu bez hodin, DNS a HTTP.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-48374aa8a7407f48"></a>
## `DexcomPozadiKlient.nactiUdaje`

Identita `SYMBOL-48374aa8a7407f48`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:298`.

```dart
static Future<DexcomUdajePozadi?> nactiUdaje({Future<String?> Function(String klic)? cti})
```

**Účel.** Zkusí přečíst pouze potřebné údaje Dexcomu z telefonu.

**Vstupy a jednotky.** Volitelné cti; jinak FlutterSecureStorage.read.

**Výsledek.** Objekt nebo null pro nepřipojeno/chybějící hodnoty/chybu čtení.

**Postup.** connected musí být přesně true; čte jméno/heslo a region default ous; bez trim.

**Vedlejší účinky.** Čtení trezoru, při chybě debugPrint pouze runtimeType; nezapisuje.

**Chyby a meze.** Prázdné jméno/heslo null, whitespace sám není prázdný. Nemá vlastní timeout trezoru.

**Volající a návaznosti.** Lazy closure udajeDexcomu v background;null vede k jiným cestám.

**Čas a souběh.** Jednotlivá čtení trezoru jsou await v pořadí connected, jméno, heslo, region. Není zde vlastní timeout ani atomický snapshot všech klíčů.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-6cce325a948f2a38"></a>
## `DexcomPozadiKlient.nactiUdaje.read`

Identita `SYMBOL-6cce325a948f2a38`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:301`.

```dart
(String klic) => const FlutterSecureStorage().read(key:klic)
```

**Účel.** Výchozí adaptér načtení jednoho secure klíče.

**Vstupy a jednotky.** Název klíče předaný nactiUdaje.

**Výsledek.** Future&lt;String?&gt;.

**Postup.** Vytvoří const adaptér a vyvolá read.

**Vedlejší účinky.** I/O trezoru; žádné write.

**Chyby a meze.** Výjimku z awaited read tlumí okolní nactiUdaje; callback sám catch nemá.

**Volající a návaznosti.** nactiUdaje pouze pokud není injektované cti.

**Čas a souběh.** Vrací Future jednoho secure read bez vlastního timeoutu; chybu z await řeší obal nactiUdaje.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-a94c42c9e25b074e"></a>
## `DexcomPozadiKlient.nacti`

Identita `SYMBOL-a94c42c9e25b074e`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:325`.

```dart
static Future<DexcomPozadiVysledek> nacti({required DexcomUdajePozadi udaje,required SharedPreferences prefs,required http.Client klient,Future<bool> Function()? smiPrihlasit,DateTime Function()? hodiny})
```

**Účel.** Provede jeden omezený pokus o přímá Share data.

**Vstupy a jednotky.** Požadované udaje, prefs a klient. Volitelné hodiny mají výchozí DateTime.now; smiPrihlasit je nepovinný asynchronní guard před novým loginem.

**Výsledek.** Výsledek ok/konfigurační nebo chybový kód.

**Postup.** Při rozdílném klíči region a jméno zapomene session. Udržuje lokální počítadla nejvýše jednoho loginu a dvou čtení. Po expirované session smaže cache a využije zbývající login; při vyčerpání vrátí dexcom_relace.

**Vedlejší účinky.** HTTP požadavky, paměťová cache, odklad v prefs a debug výpis typu výjimky. Neukládá CGM do DAO ani údaje do trezoru.

**Chyby a meze.** Timeout, IO a ClientException mapuje na síť; FormatException a TypeError na parsování; ostatní na obecnou výjimku. Limit jednoho HTTP await neomezuje všechny await ani více izolátů.

**Volající a návaznosti.** _bgSyncCGM.nactiDexcomPrimo; pozdější A3 chrání použití dat.

**Čas a souběh.** Počítadla 1 login/2 reads jsou lokální tomuto volání. Hodiny lze předat; každý HTTP await má 10 s, ale celé volání ani souběžné runnery tím limitovány nejsou.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-b898cf20b6b41df0"></a>
## `DexcomPozadiKlient.nacti.prihlas`

Identita `SYMBOL-b898cf20b6b41df0`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:343`.

```dart
Future<DexcomPozadiVysledek?> prihlas()
```

**Účel.** Hlídá počet přihlášení, sdílený odklad a změnu účtu před loginem.

**Vstupy a jednotky.** Closure používá údaje, prefs, hodiny, volitelný guard a lokální počet loginů.

**Výsledek.** Null po úspěšném loginu nebo při vyčerpaném rozpočtu; jinak chybový výsledkový objekt.

**Postup.** Původní rozpočet, odklad a guard zůstávají datovaným kontextem. Změna na řádku 365 z 5. listopadu po neúspěšném loginu testuje `spustitOdklad(v.kod)`: počet a čas zapisuje pro odmítnutí, zámek i nový kód `dexcom_429`. Úspěšná větev uložení session a resetu odkladu se zdrojově nezměnila. Nová revize neobnovuje celý rodičovský tok.

**Ruční příklad — NOT_EXECUTED.** Login bez session s novým kódem awaituje existující zapisovač odkladu a vrátí stejnou chybu. Samo to nepotvrzuje úspěch zápisu uložených předvoleb.

**Vedlejší účinky.** Mění lokální počítadlo/cache a prefs; volá HTTP login.

**Chyby a meze.** Null zde samo nepotvrzuje login: nacti kontroluje obnovení cache. Konfigurační stavy mají pocitatJakoChybu=false.

**Volající a návaznosti.** Pouze nacti; při validnícachedsession se tato guard větev nemusí volat.

**Čas a souběh.** Odklad a účet kontroluje před HTTP loginem; přes await se stav může změnit. Úspěšná cache je pouze v izolátu a dvě prefs operace netvoří globální rezervaci.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-21a75b7c61fd27e7"></a>
## `DexcomPozadiKlient._kodVyjimky`

Identita `SYMBOL-21a75b7c61fd27e7`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:396`.

```dart
static String _kodVyjimky(Object e)
```

**Účel.** Převede typ výjimky na omezený diagnostický kód.

**Vstupy a jednotky.** Objekt výjimky.

**Výsledek.** Timeout/IO/ClientException→dexcom_sit;Format/Type→dexcom_parse;ostatní→dexcom_exception.

**Postup.** Typové testy bez inspekce zprávy.

**Vedlejší účinky.** Bez I/O ani logování obsahu.

**Chyby a meze.** Například RangeError spadne do obecné chyby, ne nutně parse.

**Volající a návaznosti.** nacti catch a _prihlasit catch.

**Čas a souběh.** Synchronní typová klasifikace bez hodin; sama nečeká, neopakuje požadavek ani nezapisuje čas chyby.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-26967a21e38f9f04"></a>

## `DexcomPozadiKlient.spustitOdklad`

Identita `SYMBOL-26967a21e38f9f04`; nová skutečná metoda na řádcích 406–407, revize 5. 11. 2026. Běh **NOT_EXECUTED**.

```dart
static bool spustitOdklad(String? kod)
```

**Účel.** Určí, zda výsledkový kód má spustit záznam odkladu dalšího přihlášení.

**Vstupy a jednotky.** kod: String? je povinně předaný kód, jehož hodnota může být také `null`. Prázdný ani null vstup se nepřevádí na jiný kód.

**Výsledek.** bool; true pouze pro kodOdmitnuto, kodZamek nebo kodPrilisCasto.

**Postup.** Vrací logické NEBO tří přesných porovnání kod == kodOdmitnuto || kod == kodZamek || kod == kodPrilisCasto. Neprovádí substring, převod velikosti písmen ani parsování číselného statusu.

**Vedlejší účinky.** Žádné vlastní I/O, změna prefs, session, počítadla nebo hodin. Jde o rozhodnutí; samotný odklad zapisuje jiná funkce.

**Chyby a meze.** Nezachytává výjimky ani neověřuje význam libovolného dalšího řetězce. Ostatní řetězce i null dávají false při deklarovaném vstupním typu.

**Volající a návaznosti.** DexcomPozadiKlient.nacti.prihlas na řádku 365, před await zapisovače odkladu. Getter DexcomPozadiVysledek.odmitnuto tuto funkci nevolá a dál obsahuje jen dva původní kódy.

**Čas a souběh.** Synchronní čisté porovnání. True neznamená nové odmítnutí údajů, okamžité odhlášení, zastavení běžícího cyklu ani schválení funkčnosti na zařízení.

**Ruční příklad — NOT_EXECUTED.** Pro `kodPrilisCasto` vrací true, pro null a jiný kód false. Getter `odmitnuto` nový kód nezahrnuje. Pro dva původní kódy vrací dál true; nic nepřihlašuje ani nezapisuje.

[Rozlišení chyby a odkladu](../../technika/dexcom-prime-cteni-na-pozadi.md#dexcom-429-odklad).

<a id="symbol-6cc11ab283a3f3c1"></a>
## `DexcomPozadiKlient.klasifikujOdmitnuti`

Identita `SYMBOL-6cc11ab283a3f3c1`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:412`.

```dart
static String? klasifikujOdmitnuti(int status,String telo)
```

**Účel.** Rozpozná přihlašovací zámek/odmítnutí z vybraných signálů.

**Vstupy a jednotky.** HTTPstatus a tělo jako String.

**Výsledek.** Nová první větev z 5. listopadu pro HTTP `429` vrací `kodPrilisCasto`, tedy `dexcom_429`, místo původního zámku. Dosavadní textové větve pro zámek, neplatné přihlašovací údaje a zbývající návrat null se nemění; zůstávají datovaným kontextem.

**Postup.** Vlastní změna je na řádku 413: status `429` má přednost před převodem nebo prohledáním těla. Zbývající tělo klasifikátoru je zdrojově shodné s původním úsekem a jeho textové predikáty se tímto znovu neposuzují.

**Ruční příklad — NOT_EXECUTED.** Při statusu `429` se vrátí `dexcom_429`, i kdyby předané tělo jinak obsahovalo signál zámku. Není to vykonaný síťový pokus.

**Vedlejší účinky.** Bez I/O, tělo samo neloguje.

**Chyby a meze.** Není úplný vendor error parser; login caller používá jen non-200; read429 touto funkcí neprochází.

**Volající a návaznosti.** _prihlasit při ne200 jednotlivých login kroků.

**Čas a souběh.** Synchronní textová klasifikace bez hodin a prefs; sama nezahajuje ani neprodlužuje odklad.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-2198983bacb46300"></a>
## `DexcomPozadiKlient._unquote`

Identita `SYMBOL-2198983bacb46300`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:424`.

```dart
static String? _unquote(String raw)
```

**Účel.** Zjednodušeně odstraní obalové uvozovky odpovědi loginu.

**Vstupy a jednotky.** Syrový String.

**Výsledek.** Trimovaný obsah nebo null pro prázdno.

**Postup.** Trim; při jedněch krajních doublequotes odřízne; znovu trim.

**Vedlejší účinky.** Bez I/O.

**Chyby a meze.** Nejde o JSON string decode, validaciUUID nebo ověření session; neřeší escape sekvence.

**Volající a návaznosti.** _prihlasit pro accountId/session.

**Čas a souběh.** Synchronní úprava řetězce bez hodin a session úložiště; neověřuje dobu platnosti vráceného identifikátoru.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-fd455b736d599a9c"></a>
## `DexcomPozadiKlient._prihlasit`

Identita `SYMBOL-fd455b736d599a9c`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:433`.

```dart
static Future<({String? session,String? kod})> _prihlasit(http.Client klient,String base,DexcomUdajePozadi udaje)
```

**Účel.** Získá cloudovou session přes account ID a heslo.

**Vstupy a jednotky.** Předaný HTTP klient, pevný base, údaje; veřejné applicationId a hlavičky.

**Výsledek.** Record se session a kódem; při úspěchu je session nenull.

**Postup.** UUID tvar jména přeskočí Authenticate; jinak POST Authenticate. Potom POST LoginById. Prázdné a nulové identifikátory odmítne; non-200 klasifikuje.

**Vedlejší účinky.** Jeden nebo dva HTTP POSTy, každý s desetisekundovým await limitem; debug log obsahuje pouze typ výjimky.

**Chyby a meze.** Jiný tvar neprázdné session z HTTP 200 nevaliduje. Výjimku klasifikuje podle typu; odklad sama neukládá.

**Volající a návaznosti.** nacti.prihlas; jeden login pokus zahrnuje oba HTTP kroky.

**Čas a souběh.** Jeden nebo dva sériové HTTP POSTy, každý s timeout 10 s. Sama nesdílí login budget mezi runnery a nezapisuje čas odkladu.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-4e9bf245291e8ec0"></a>
## `DexcomPozadiKlient._precist`

Identita `SYMBOL-4e9bf245291e8ec0`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:497`.

```dart
static Future<({DexcomPozadiVysledek? vysledek})> _precist(http.Client klient,String base,String session,DateTime ted)
```

**Účel.** Načte nejnovější Share body a odliší expirovanou session.

**Vstupy a jednotky.** Session v query; minutes=60, maxCount=12, tělo {}; ted určuje budoucí mez.

**Výsledek.** Record(null)signalizuje re-login; jinak ok/parse/no_data/http kód.

**Postup.** POST ReadLatest. U non-200 je chyba session signálem null, ostatní vracejí HTTP kód. U 200 znamená null parseru parse chybu, prázdný seznam no_data a neprázdný seznam ok.

**Vedlejší účinky.** HTTP s desetisekundovým await limitem; session v URL se zde neloguje.

**Chyby a meze.** Catch nemá. HTTP timeout, chybu URI nebo výjimku parseru řeší nacti. HTTP 429 z čtení neinkrementuje počet odmítnutých loginů.

**Volající a návaznosti.** nacti while max2 read.

**Čas a souběh.** POST má timeout 10 s; předaný ted slouží parseru. Query žádá 60 minut/12 bodů, nikoli záruku stáří, velikosti odpovědi nebo délky celého cyklu.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-54b2922957262f21"></a>
## `DexcomPozadiKlient._jeChybaRelace`

Identita `SYMBOL-54b2922957262f21`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:536`.

```dart
static bool _jeChybaRelace(int status,String body)
```

**Účel.** Rozpozná signál k jednomu obnovení session.

**Vstupy a jednotky.** Status a tělo neúspěšného čtení.

**Výsledek.** True pro 401, pro 500 s prázdným tělem po trim nebo při podřetězci sessionidnotfound, sessionnotvalid, invalidsession či sessionid.

**Postup.** Nejprve dvě statusové podmínky, potom podřetězce v těle převedeném na malá písmena.

**Vedlejší účinky.** Bez I/O.

**Chyby a meze.** Podřetězec sessionid není úplnou validací chybového schématu. Samostatný helper status neomezuje; _precist jej volá jen pro non-200.

**Volající a návaznosti.** _precist při neúspěšném HTTP statusu.

**Čas a souběh.** Synchronní kontrola statusu/těla; sama neurčuje expiraci podle hodin ani neprovádí další login.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-5a7b1f3c8010fbc3"></a>
## `DexcomPozadiKlient.parsujCteni`

Identita `SYMBOL-5a7b1f3c8010fbc3`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:551`.

```dart
static List<Map<String,dynamic>>? parsujCteni(String telo,{required DateTime ted})
```

**Účel.** Normalizuje Share odpověď do řady pro pozadí.

**Vstupy a jednotky.** JSON tělo, ted, Value v mg/dL a WT v milisekundách.

**Výsledek.** Body od nejnovějších: value v mmol/L, timestamp UTC ISO, source a idempotency_key; prázdné tělo nebo žádné platné body dávají []; chybný JSON nebo non-List dávají null.

**Postup.** Value.toInt a dělení 18; rozsah 0,5 až 40; WT na sekundovou epochu; vyřazení nad ted + 15 min; mapa po epochách, poslední vstup vyhrává; sestupné řazení.

**Vedlejší účinky.** Nová mapa a seznam v RAM; bez DB, prefs a HTTP.

**Chyby a meze.** Catch obaluje pouze jsonDecode. Například RangeError při tvorbě DateTime může uniknout do nacti. Parser neomezuje počet na 12 ani nejstarší datum; negarantuje prahový alarm.

**Volající a návaznosti.** _precist;další stáří a deduplikaci řeší BackgroundCgmService.

**Čas a souběh.** Použije předaný ted+15 min; epoch ms ořízne směrem k nule na sekundy UTC. Deduplikuje jen tuto odpověď a neomezuje nejstarší čas ani počet bodů.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-4e7812060d0ab44e"></a>
## `DexcomPozadiKlient.parsujCteni.sortByEpochDescending`

Identita `SYMBOL-4e7812060d0ab44e`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:585`.

```dart
(int a,int b) => b.compareTo(a)
```

**Účel.** Seřadí zachované sekundové epochy od nejnovější.

**Vstupy a jednotky.** Dva celočíselné klíče.

**Výsledek.** Komparačníint z b.compareTo(a).

**Postup.** Obrácené číselné porovnání.

**Vedlejší účinky.** Volající sort mění vlastní seznam klíčů.

**Chyby a meze.** Nedělá deduplikaci ani kontrolu stáří nebo počtu; ty jsou oddělené.

**Volající a návaznosti.** parsujCteni keys.toList().sort.

**Čas a souběh.** Synchronní číselné porovnání pro lokální sort; nemá hodiny a neurčuje novost vůči dříve alarmovanému bodu.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).

<a id="symbol-36c786a9fcd9d58d"></a>
## `DexcomPozadiKlient._parseWtMillis`

Identita `SYMBOL-36c786a9fcd9d58d`; zdroj `mobile/lib/core/services/dexcom_pozadi.dart:589`.

```dart
static int? _parseWtMillis(String? wt)
```

**Účel.** Vytáhne celočíselnou hodnotu milisekund z WT.

**Vstupy a jednotky.** Nullable String.

**Výsledek.** Celočíselné milisekundy nebo null.

**Postup.** První podřetězec Date((-?digits) bez požadavku na zbytek zápisu; jinak int.tryParse po trim.

**Vedlejší účinky.** Bez I/O.

**Chyby a meze.** Nepotvrzuje úplnou syntaxi vendor Date, rozsah DateTime ani budoucnost.

**Volající a návaznosti.** parsujCteni po filtru Value.

**Čas a souběh.** Synchronní převod na celé ms bez hodin, časového pásma a kontroly rozsahu DateTime; budoucnost posuzuje až volající parser.

[Kontext modulu](../../technika/dexcom-prime-cteni-na-pozadi.md).
