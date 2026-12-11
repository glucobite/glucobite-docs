# Připomínky nové verze souhlasu

[Reference](../README.md) · [Mobilní souhlasy a připomínky](../../technika/souhlasy-mobil.md) · [Uživatelský návod](../../uzivatel/souhlasy.md)

Úplná reference uvedených modulů; související dokumentační ověření dohromady obsahuje 78 symbolů pěti celých souborů a 101 izolovaných kontrol.

## Modul `mobile/lib/core/services/reconsent_notifikace.dart`

<a id="symbol-a6ba056878181792"></a>
### `PlanovanaPripominka`

**ID:** `SYMBOL-a6ba056878181792` · **Umístění:** `mobile/lib/core/services/reconsent_notifikace.dart:64`

```dart
class PlanovanaPripominka
```

Datový popis jedné administrativní připomínky: pořadí, absolutní čas, titulek a tělo.

**Vstupy, výsledek, účinky a meze:** Nemá přístup k OS ani preferencím. Pole čte naplanujJednou a předává do ScheduledNotificationQueue; samotná existence hodnoty nedokládá doručení.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-84969b5d0ddd48f0"></a>
### `PlanovanaPripominka.new`

**ID:** `SYMBOL-84969b5d0ddd48f0` · **Umístění:** `mobile/lib/core/services/reconsent_notifikace.dart:67`

```dart
const PlanovanaPripominka({
    required this.poradi,
    required this.fireAt,
    required this.title,
    required this.body,
  })
```

Uchová povinné poradi, fireAt, title a body.

**Vstupy, výsledek, účinky a meze:** Konstruktor neomezuje pořadí na 1–3 ani čas na budoucnost; platný plán vytváří naplanuj. Data jsou final, bez vedlejších účinků.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-8f18fbf014df141b"></a>
### `PlanovanaPripominka.toString`

**ID:** `SYMBOL-8f18fbf014df141b` · **Umístění:** `mobile/lib/core/services/reconsent_notifikace.dart:80`

```dart
String toString()
```

Vrátí text s pořadím, časem a titulkem pro orientaci v diagnostice/testu.

**Vstupy, výsledek, účinky a meze:** Neobsahuje tělo oznámení; neplánuje žádný termín. Jde pouze o reprezentaci této datové hodnoty.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-be3343799c7dcbf9"></a>
### `ReconsentNotifikace`

**ID:** `SYMBOL-be3343799c7dcbf9` · **Umístění:** `mobile/lib/core/services/reconsent_notifikace.dart:84`

```dart
class ReconsentNotifikace
```

Statická obálka výpočtu, jednorázového naplánování a rušení připomínek lhůty.

**Vstupy, výsledek, účinky a meze:** Používá kanál reconsent_lhuta, pevná ID7301–7303, nejvýše 3 položky, importance default a vibrate=false. Značka jednorázovosti je podle globální verze; není shodná s per-purpose limity dialogů. OS/frontu deleguje jiné službě.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-9c53d9e23457bd54"></a>
### `ReconsentNotifikace._`

**ID:** `SYMBOL-9c53d9e23457bd54` · **Umístění:** `mobile/lib/core/services/reconsent_notifikace.dart:85`

```dart
ReconsentNotifikace._()
```

Soukromý konstruktor brání běžnému vytváření instancí statické služby.

**Vstupy, výsledek, účinky a meze:** Bez stavu, I/O nebo plánování; ostatní rozhraní je statické.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-c65b9310dd652d07"></a>
### `ReconsentNotifikace.naplanovanoKlic`

**ID:** `SYMBOL-c65b9310dd652d07` · **Umístění:** `mobile/lib/core/services/reconsent_notifikace.dart:98`

```dart
static String naplanovanoKlic(int verze)
```

Vrátí klíč reconsent_notif_planovano_v\<verze> pro boolean značku již sestaveného plánu.

**Vstupy, výsledek, účinky a meze:** Verze přichází z prompt.version, tedy globálu. Klíč neobsahuje účel ani účet a není odvozen od konkrétního termínu. Zrušení značku ponechává.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-8ad841a6a9b7a1db"></a>
### `ReconsentNotifikace.naplanuj`

**ID:** `SYMBOL-8ad841a6a9b7a1db` · **Umístění:** `mobile/lib/core/services/reconsent_notifikace.dart:105`

```dart
static List<PlanovanaPripominka> naplanuj({
    required LhutaObnoveni lhuta,
    required DateTime ted,
    required List<String> nazvyUcelu,
  })
```

Z lhůty, předaného času a jmen účelů vytvoří nejvýše tři seřazené položky: první dnes, prostřední při zbývající polovině celkové délky, poslední při nule.

**Vstupy, výsledek, účinky a meze:** Bez lhuta.maCoRict, při celkem<=0 nebo zbyva<=0 vrací prázdný seznam. Bere nejkratší zbývající dny napříč mapou. Poledne je místní; minulý první termín posune o minutu, další minulé přeskočí. Výsledek je neměnný. První text uvádí celkovou délku i při částečně uplynulé lhůtě; společné poledne prvního a prostředního neslučuje. Čistý výpočet, bez hodin mimo parametr ted, prefs a OS.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-8f94e1e4dc9d1226"></a>
### `ReconsentNotifikace.naplanuj.pridej`

**ID:** `SYMBOL-8f94e1e4dc9d1226` · **Umístění:** `mobile/lib/core/services/reconsent_notifikace.dart:133`

```dart
void pridej(int poradi, int zbyvaVTenDen, String title, String body)
```

Převede cílový zbývající počet dnů na offset od ted, nastaví poledne a vloží položku pod jejím pořadím.

**Vstupy, výsledek, účinky a meze:** Záporný offset přeskočí. U pořadí>1 přeskočí i již minulé dnešní poledne; první minulý termín posune na ted+1min. Stejné pořadí by přepsalo kandidáta, stejné fireAt různých pořadí zůstává.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-c2924172ddb414ed"></a>
### `ReconsentNotifikace.naplanuj.@sort:1`

**ID:** `SYMBOL-c2924172ddb414ed` · **Umístění:** `mobile/lib/core/services/reconsent_notifikace.dart:177`

```dart
(a, b)
```

Seřadí plánované připomínky podle fireAt vzestupně.

**Vstupy, výsledek, účinky a meze:** Při shodném čase vrací 0; není přidána zvláštní priorita pořadí ani slučování. Následné take(maxPripominek) omezí délku.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-31ad33abe9cd4a73"></a>
### `ReconsentNotifikace._vPoledne`

**ID:** `SYMBOL-31ad33abe9cd4a73` · **Umístění:** `mobile/lib/core/services/reconsent_notifikace.dart:182`

```dart
static DateTime _vPoledne(DateTime d)
```

Z roku, měsíce a dne vytvoří místní DateTime ve 12:00.

**Vstupy, výsledek, účinky a meze:** Nevynucuje časovou zónu vstupu, UTC vstup zrekonstruuje jako lokální datum. V běžné cestě ted pochází z DateTime.now. Samo nepřevádí serverový deadline ani neřeší změnu časové zóny telefonu.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-042d9d70a4bb631f"></a>
### `ReconsentNotifikace.naplanujJednou`

**ID:** `SYMBOL-042d9d70a4bb631f` · **Umístění:** `mobile/lib/core/services/reconsent_notifikace.dart:191`

```dart
static Future<void> naplanujJednou({
    required LhutaObnoveni lhuta,
    required int verze,
    required List<String> nazvyUcelu,
    DateTime Function()? now,
    SharedPreferences? prefs,
  })
```

Načte/reloadne preference, přeskočí již označenou globální verzi a jinak vypočte plán, sekvenčně enqueue všechny položky a až pak uloží značku true.

**Vstupy, výsledek, účinky a meze:** Prázdný plán značku neukládá. Výjimku loguje a nešíří; částečný enqueue může ponechat první položky bez značky a příští pokus je znovu předá stejné frontě. Nemá vlastní transakci ani lokální zámek proti souběhu. Dodané prefs/now dovolují izolované ověření, vlastní OS doručení tím potvrzené není.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-a280830d47b378c3"></a>
### `ReconsentNotifikace.zrus`

**ID:** `SYMBOL-a280830d47b378c3` · **Umístění:** `mobile/lib/core/services/reconsent_notifikace.dart:239`

```dart
static Future<void> zrus({SharedPreferences? prefs})
```

Sekvenčně požádá frontu o cancel ID7301,7302,7303, potom načte/reloadne preference a zaloguje dokončení.

**Vstupy, výsledek, účinky a meze:** Značky naplánováno nemaže. Celý blok má jedno zachytávání chyb; pokud prostřední cancel selže, další ID se v tomto průchodu nepokusí zrušit. Nejde o per-purpose zrušení ani o potvrzení změny souhlasu na serveru.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

