# Reference mobilního kontaktu: klient a řádek Nastavení

[Reference](../README.md) · [Návod](../../uzivatel/kontakt.md) · [Datový tok](../../technika/kontakt-a-provozni-nastaveni.md)

Celý klient má osm definic a celá dlaždice devět. Sada 37 kontrol vykonala původní klientský kód a vybrané načtení/setState/mailto callbacky; ostatní widgetové definice jsou ověřené čtením. Dio, GetIt, stav a launcher byly výslovné RAM náhrady. Neproběhl Flutter render, otevření pošty nebo odeslání zprávy.

## Modul `mobile/lib/data/remote/kontakt_api_client.dart`

<a id="symbol-375e4810c5ea0921"></a>
### `KontaktStav`

**ID:** `SYMBOL-375e4810c5ea0921` · **Umístění:** `mobile/lib/data/remote/kontakt_api_client.dart:12`

```dart
enum KontaktStav
```

Pojmenovává tři výsledky čtení kontaktu pro mobilní řádek.

**Vstupy, výsledek, účinky a meze:** Nastaven znamená použitelný text adresy, nenastaven také prázdnou/vadnou odpověď nebo kompatibilní HTTP 404, nedostupny jinou chybu načtení. Stav nenastaven proto neprokazuje jedinou konkrétní příčinu na serveru.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-3c58d3876a1d2567"></a>
### `KontaktVysledek`

**ID:** `SYMBOL-3c58d3876a1d2567` · **Umístění:** `mobile/lib/data/remote/kontakt_api_client.dart:14`

```dart
class KontaktVysledek
```

Přenáší stav kontaktu a případně jeho adresu.

**Vstupy, výsledek, účinky a meze:** Nosič má KontaktStav a nullable String email. Nemá vlastní síť nebo cache a konstruktor nevynucuje soulad email se stavem. UI dovolí klepnutí jen při nastaven a nenull email.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-b79c0e24bf9aa3c8"></a>
### `KontaktVysledek.new`

**ID:** `SYMBOL-b79c0e24bf9aa3c8` · **Umístění:** `mobile/lib/data/remote/kontakt_api_client.dart:15`

```dart
const KontaktVysledek(this.stav, {this.email})
```

Uloží výsledek kontaktu bez změny předaných hodnot.

**Vstupy, výsledek, účinky a meze:** Const konstruktor přijímá povinný stav a volitelný email. Neprovádí validaci, trim ani otevření pošty. Používají jej parser, síťový klient a chybové větve dlaždice.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-20ef8ce02414b392"></a>
### `jePouzitelnyEmail`

**ID:** `SYMBOL-20ef8ce02414b392` · **Umístění:** `mobile/lib/data/remote/kontakt_api_client.dart:23`

```dart
bool jePouzitelnyEmail(String? s)
```

Provede základní místní kontrolu, zda lze text nabídnout jako poštovní adresu.

**Vstupy, výsledek, účinky a meze:** Null nebo po trim prázdný text odmítne. Nejvýše 254 znaků, žádný whitespace, právě jedno @ s neprázdnou levou částí a doména s tečkou mimo oba okraje. Neověřuje kompletní gramatiku ani doručitelnost: například dvě vnitřní tečky domény toto pravidlo neodmítne. Vstup nepřepisuje a nic neodesílá.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-5cc5775197bac435"></a>
### `kontaktZOdpovedi`

**ID:** `SYMBOL-5cc5775197bac435` · **Umístění:** `mobile/lib/data/remote/kontakt_api_client.dart:35`

```dart
KontaktVysledek kontaktZOdpovedi(Object? data)
```

Převede obecnou odpověď na nastavený nebo nenastavený kontakt.

**Vstupy, výsledek, účinky a meze:** Jen Map s email typu String, který projde jePouzitelnyEmail, dává nastaven s oříznutým textem. Ostatní tvary, null, jiné typy a vadná adresa vrací nenastaven. Nevyhazuje zde transportní chybu; tu řeší volající nacti.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-1fee92f06761addc"></a>
### `KontaktApiClient`

**ID:** `SYMBOL-1fee92f06761addc` · **Umístění:** `mobile/lib/data/remote/kontakt_api_client.dart:47`

```dart
class KontaktApiClient
```

Načítá kontakt vlastního backendu přes dodané Dio.

**Vstupy, výsledek, účinky a meze:** Vlastní dio a konstantu /api/v1/app/kontakt. Nepřihlašuje účet, neudržuje vlastní cache, adresu neukládá do databáze a nepředává e-mailovou zprávu. Dlaždice klienta vytváří nad sdíleným ApiClient.dio.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-91381d4e5c632c73"></a>
### `KontaktApiClient.new`

**ID:** `SYMBOL-91381d4e5c632c73` · **Umístění:** `mobile/lib/data/remote/kontakt_api_client.dart:48`

```dart
KontaktApiClient({required this.dio})
```

Převezme síťového klienta pro kontaktní požadavek.

**Vstupy, výsledek, účinky a meze:** Povinné Dio se uloží bez požadavku nebo ověření přihlášení. Připojení, tokenové interceptory a případné transportní politiky vlastní sdílená síťová vrstva.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-304a1a64272a40b8"></a>
### `KontaktApiClient.nacti`

**ID:** `SYMBOL-304a1a64272a40b8` · **Umístění:** `mobile/lib/data/remote/kontakt_api_client.dart:54`

```dart
Future<KontaktVysledek> nacti()
```

Načte kontakt a rozliší nenastavený údaj od chyby požadavku.

**Vstupy, výsledek, účinky a meze:** Await GET na konstantní cestu předá kontaktZOdpovedi. DioException s HTTP 404 vrací nenastaven pro starší server, ostatní DioException a catch jiné chyby vrací nedostupny. Bez vlastního retry, logování nebo cache. Odmítnuté přihlášení se tím rovněž může zobrazit obecným stavem nedostupny, nikoli nutně doslovným výpadkem sítě.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

## Modul `mobile/lib/presentation/widgets/kontakt_tile.dart`

<a id="symbol-52bcf71f63ed220f"></a>
### `KontaktTile`

**ID:** `SYMBOL-52bcf71f63ed220f` · **Umístění:** `mobile/lib/presentation/widgets/kontakt_tile.dart:9`

```dart
class KontaktTile
```

Zobrazuje kontakt provozovatele vybraného serveru v Nastavení.

**Vstupy, výsledek, účinky a meze:** StatefulWidget přijímá volitelný asynchronní loader pro test nebo vložené prostředí. Běžně se vytvoří v SettingsPage. Adresu nemá natvrdo a sama zprávu neodesílá; životní cyklus načtení vlastní její stav.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-cd5f9350629930ec"></a>
### `KontaktTile.new`

**ID:** `SYMBOL-cd5f9350629930ec` · **Umístění:** `mobile/lib/presentation/widgets/kontakt_tile.dart:14`

```dart
const KontaktTile({super.key, this.nacti})
```

Vytvoří kontaktní řádek s volitelným vlastním načítáním.

**Vstupy, výsledek, účinky a meze:** Const konstruktor se super.key a nullable nacti. Loader sám nevolá; jeho přednost se použije až ve stavu. Bez výchozí adresy, síťových nebo úložných účinků.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-a29d8efe6541f89a"></a>
### `KontaktTile.createState`

**ID:** `SYMBOL-a29d8efe6541f89a` · **Umístění:** `mobile/lib/presentation/widgets/kontakt_tile.dart:19`

```dart
State<KontaktTile> createState()
```

Připraví místní stav pro jediné vykreslené kontaktní místo.

**Vstupy, výsledek, účinky a meze:** Vrací novou _KontaktTileState. Vlastní načtení začne v initState; vytvoření stavu není potvrzením dostupnosti backendu. Tato metoda byla zkontrolována čtením, nikoli ve skutečném Flutter životním cyklu.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-a251724c44415897"></a>
### `_KontaktTileState`

**ID:** `SYMBOL-a251724c44415897` · **Umístění:** `mobile/lib/presentation/widgets/kontakt_tile.dart:23`

```dart
class _KontaktTileState
```

Vlastní poslední načtený výsledek a jeho zobrazení.

**Vstupy, výsledek, účinky a meze:** _vysledek je zpočátku null, tedy načítání. Stav nemá zvláštní obnovovací tlačítko, lifecycle posluchač ani vlastní trvalé uložení. Změny dat se promítnou po _nacti a setState, pokud je widget stále připojený.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-bc0dc148bdec8b8b"></a>
### `_KontaktTileState.initState`

**ID:** `SYMBOL-bc0dc148bdec8b8b` · **Umístění:** `mobile/lib/presentation/widgets/kontakt_tile.dart:26`

```dart
void initState()
```

Zahájí načtení kontaktu při vzniku dlaždice.

**Vstupy, výsledek, účinky a meze:** Volá super.initState a spustí _nacti bez čekání. Nevytváří periodickou obnovu a neotevírá poštovní aplikaci. Průchod této metody ve Flutteru nebyl proveden; vlastní tělo načtení má izolované kontroly.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-a8d773ed82ae2373"></a>
### `_KontaktTileState._nacti`

**ID:** `SYMBOL-a8d773ed82ae2373` · **Umístění:** `mobile/lib/presentation/widgets/kontakt_tile.dart:32`

```dart
Future<void> _nacti()
```

Získá výsledek preferovaným loaderem a uloží jej pouze živému widgetu.

**Vstupy, výsledek, účinky a meze:** Vlastní widget.nacti má přednost. Jinak při registrovaném ApiClient vytvoří KontaktApiClient nad jeho Dio; bez registrace i při libovolném catch použije nedostupny. Po await kontroluje mounted a pouze potom setState. Nezavádí vlastní časový limit, zrušení nebo generaci požadavku. Původní metoda byla vykonána s RAM okolím.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-8b729dbeef1332a0"></a>
### `_KontaktTileState._nacti.@setState:1`

**ID:** `SYMBOL-8b729dbeef1332a0` · **Umístění:** `mobile/lib/presentation/widgets/kontakt_tile.dart:47`

```dart
()
```

Předá právě získaný výsledek do místního stavu řádku.

**Vstupy, výsledek, účinky a meze:** Po kladném mounted nastaví _vysledek=v. Neodesílá zprávu ani druhý požadavek. Callback vykonává Flutter setState; v izolované kontrole jeho běh řídila výslovná paměťová náhrada.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="symbol-cd46443853e5083a"></a>
### `_KontaktTileState.build`

**ID:** `SYMBOL-cd46443853e5083a` · **Umístění:** `mobile/lib/presentation/widgets/kontakt_tile.dart:50`

```dart
Widget build(BuildContext context)
```

Vybere podtitul a dostupnost otevření poštovní aplikace podle stavu.

**Vstupy, výsledek, účinky a meze:** Při null výsledku nemá podtitul. Jen stav nastaven může poskytnout email; jinak lokalizovaný text rozlišuje nedostupny a nenastaven. ListTile má klíč u14_kontakt_tile, ikonu a lokalizovaný Kontakt. OnTap je null bez email, jinak vytvoří mailto callback. Vykreslení, témata a přístupnost ověřeny pouze čtením.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).

<a id="ui-contact-open-mail"></a>
<a id="symbol-8ae3ec25429108f3"></a>
### `_KontaktTileState.build.@callback:1`

**ID:** `SYMBOL-8ae3ec25429108f3` · **Umístění:** `mobile/lib/presentation/widgets/kontakt_tile.dart:68`

```dart
()
```

Otevře poštovní aplikaci s adresou bez předvyplněné zprávy.

**Vstupy, výsledek, účinky a meze:** UI-CONTACT-OPEN-MAIL: volá launchUrl(Uri(scheme: mailto, path: email)). Neobsahuje předmět, tělo ani automatické odeslání. Výsledek launchUrl se zde samostatně nezpracovává a není vlastní chybové hlášení. Izolovaná kontrola použila pouze RAM launcher; žádná skutečná aplikace se neotevřela a zpráva nebyla odeslána.

**Souvislosti:** [Kontakt a provozní nastavení](../../technika/kontakt-a-provozni-nastaveni.md) · [Uživatelský postup](../../uzivatel/kontakt.md) · [API](../../api/kontakt.md) · [Konfigurace backendu](../../instalace/konfigurace-backendu.md).
