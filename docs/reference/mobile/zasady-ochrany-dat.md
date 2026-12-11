# Mobil: zásady ochrany osobních údajů ze serveru

[Reference](../README.md) · [Serverový endpoint a texty](../backend/zasady-ochrany-dat-ze-serveru.md) · [Obrazovka Nastavení](nastaveni-obrazovka.md) · [Testy](../testy/mobil-zasady-ze-serveru-texty-arb-kontrast-pera-a-syai.md)

V Nastavení otevře dlaždice „Zásady ochrany osobních údajů“ dialog, jehož obsah aplikace od commitu `8f1f03814` (17. 11. 2026) stahuje ze serveru, ke kterému je připojená (`GET /api/v1/app/privacy`). Dřív aplikace ukazovala pevný text, který obsahoval zastaralá tvrzení. Pevný text `privacyPolicyText` teď slouží jen jako krátká obecná záloha při chybě.

**Platnost:** Kód repozitáře od `8f1f03814` (17. 11. 2026). Obsahuje ho APK 1.47.0+63, které projekt sestavil 17. 11. 2026 z revize `527494428`; u majitele bylo nainstalované po nasazení backendu 1.56.0 (instalace nahlášena 19. 11. 2026). APK 1.46.2+62 (`7b0b6e029`) nainstalované 17. 11. 2026 tento kód nemá.

## Co uživatel uvidí

- Během načítání malý indikátor a text „Načítám zásady ze serveru…“.
- Po načtení název zásad, řádek s verzí a datem poslední úpravy, jednotlivé oddíly a na konci „Správce osobních údajů“ se jménem a e-mailem, pokud je provozovatel v nastavení serveru vyplnil. Jméno a e-mail jde označit a zkopírovat.
- Když server endpoint nemá (odpověď 404, například backend 1.55.3 a starší), viditelnou větu, že tento server zásady zatím neposkytuje, záložní text a tlačítko „Zkusit znovu“.
- Při výpadku spojení, jiné chybě serveru nebo rozbité odpovědi jinou viditelnou větu o nepodařeném načtení, záložní text a tlačítko „Zkusit znovu“. Rozbitá odpověď se nikdy nezobrazí jako zásady bez obsahu.

Jazyk dotazu odpovídá jazyku aplikace (`cs`, `en`, `sk`, jiný → `cs`). Stránka popisuje 23 definic dvou souborů. Zdroje byly přečteny celé na HEAD `828e9871a` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení.

## Soubor `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart`

Soubor má 126 řádků (SHA-256 obsahu v LF `4acf0fe0bc3a633d6ae88aee804b0b7c6742d4329733cb804d289c6c4f208e08`) a přidal ho commit `8f1f03814` (17. 11. 2026). Soubor nemá další deklarace. Komentář v záhlaví popisuje kontrakt odpovědi a tři stavy; doslovný text zásad v aplikaci není.

**Platnost:** Kód repozitáře od `8f1f03814` (17. 11. 2026). Obsahuje ho APK 1.47.0+63, které projekt sestavil 17. 11. 2026 z revize `527494428`; u majitele bylo nainstalované po nasazení backendu 1.56.0 (instalace nahlášena 19. 11. 2026). APK 1.46.2+62 (`7b0b6e029`) nainstalované 17. 11. 2026 tento kód nemá.

<a id="symbol-0a1c53d9995b5cb1"></a>
### `ZasadyStav`

**ID:** `SYMBOL-0a1c53d9995b5cb1` · **Druh:** výčet · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:16–16`

```dart
enum ZasadyStav { nacteno, serverNeposkytuje, nedostupne }
```

**Účel:** Tři výsledky načtení zásad ze serveru.

**Vstupy:** Hodnoty `nacteno`, `serverNeposkytuje`, `nedostupne`.

**Výstup:** Výčet.

**Postup:** `nacteno` = platná odpověď, `serverNeposkytuje` = server odpověděl 404 (starší verze bez endpointu), `nedostupne` = síť, jiná chyba nebo rozbitá odpověď.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Rozbitá odpověď se záměrně hlásí jako `nedostupne`, ne jako zásady bez obsahu.

**Volající a návaznosti:** `ZasadyVysledek`, `ZasadyOchranyDatApiClient.nacti`, widget `ZasadyOchranyDatObsah`.

**Čas a souběh:** Bez stavu.

<a id="symbol-394c4c74bcf65765"></a>
### `ZasadySekce`

**ID:** `SYMBOL-394c4c74bcf65765` · **Druh:** třída · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:18–23`

```dart
class ZasadySekce {
```

**Účel:** Jeden oddíl zásad v aplikaci.

**Vstupy:** Pole `nadpis` a `text` (obě `String`).

**Výstup:** Neměnná datová třída.

**Postup:** Jen nese hodnoty; prázdný nadpis nebo text může nastat, když server poslal jen jedno z nich.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádná validace.

**Volající a návaznosti:** `zasadyZOdpovedi`, `ZasadyOchranyDat.sekce`, widget zásad.

**Čas a souběh:** Bez stavu.

<a id="symbol-657bee63482f101d"></a>
### `ZasadySekce.new`

**ID:** `SYMBOL-657bee63482f101d` · **Druh:** konstruktor · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:19–19`

```dart
const ZasadySekce({required this.nadpis, required this.text});
```

**Účel:** Konstruktor oddílu zásad.

**Vstupy:** Povinné pojmenované parametry `nadpis` a `text`.

**Výstup:** Instance `ZasadySekce`.

**Postup:** Přiřadí pole; `const`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `zasadyZOdpovedi`.

**Čas a souběh:** Synchronní.

<a id="symbol-b2b5bbc002bd3b07"></a>
### `ZasadyOchranyDat`

**ID:** `SYMBOL-b2b5bbc002bd3b07` · **Druh:** třída · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:25–45`

```dart
class ZasadyOchranyDat {
```

**Účel:** Načtené zásady ochrany osobních údajů jednoho jazyka.

**Vstupy:** Pole `verze`, `jazyk`, `aktualizovano` (datum `YYYY-MM-DD` tak, jak ho poslal server), `nazev`, `sekce` a nepovinná `spravceJmeno` a `spravceEmail`.

**Výstup:** Neměnná datová třída.

**Postup:** Jen nese hodnoty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Datum ani verzi nevaliduje.

**Volající a návaznosti:** `zasadyZOdpovedi`, `ZasadyVysledek.zasady`, widget zásad.

**Čas a souběh:** Bez stavu.

<a id="symbol-e2a57c51188b8fe4"></a>
### `ZasadyOchranyDat.new`

**ID:** `SYMBOL-e2a57c51188b8fe4` · **Druh:** konstruktor · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:26–34`

```dart
const ZasadyOchranyDat({required this.verze, required this.jazyk, required this.aktualizovano, required this.nazev, required this.sekce, this.spravceJmeno, this.spravceEmail})
```

**Účel:** Konstruktor načtených zásad.

**Vstupy:** Povinné `verze`, `jazyk`, `aktualizovano`, `nazev`, `sekce`; nepovinné `spravceJmeno`, `spravceEmail`.

**Výstup:** Instance `ZasadyOchranyDat`.

**Postup:** Přiřadí pole; `const`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `zasadyZOdpovedi`.

**Čas a souběh:** Synchronní.

<a id="symbol-7c7ac322caea4361"></a>
### `ZasadyVysledek`

**ID:** `SYMBOL-7c7ac322caea4361` · **Druh:** třída · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:47–54`

```dart
class ZasadyVysledek {
```

**Účel:** Výsledek pokusu o načtení zásad: stav a při úspěchu samotné zásady.

**Vstupy:** Pole `stav: ZasadyStav` a `zasady: ZasadyOchranyDat?` (vyplněné jen u `nacteno`).

**Výstup:** Neměnná datová třída.

**Postup:** Jen nese hodnoty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Kombinaci `nacteno` bez zásad konstruktor nebrání; widget ji bere jako chybu.

**Volající a návaznosti:** `ZasadyOchranyDatApiClient.nacti`, widget zásad a jeho testy.

**Čas a souběh:** Bez stavu.

<a id="symbol-58025630eb2b32e0"></a>
### `ZasadyVysledek.new`

**ID:** `SYMBOL-58025630eb2b32e0` · **Druh:** konstruktor · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:48–48`

```dart
const ZasadyVysledek(this.stav, {this.zasady});
```

**Účel:** Konstruktor výsledku načtení.

**Vstupy:** Poziční `stav`, nepovinné pojmenované `zasady`.

**Výstup:** Instance `ZasadyVysledek`.

**Postup:** Přiřadí pole; `const`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `nacti`, widget, testy.

**Čas a souběh:** Synchronní.

<a id="symbol-7a2fb5d46e2780be"></a>
### `_neprazdny`

**ID:** `SYMBOL-7a2fb5d46e2780be` · **Druh:** funkce · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:56–60`

```dart
String? _neprazdny(Object? v) {
```

**Účel:** Pomocná funkce: vrátí oříznutý text, nebo `null`.

**Vstupy:** `v: Object?`.

**Výstup:** `String?`.

**Postup:** Když hodnota není `String`, vrátí `null`; jinak ji ořízne a prázdný výsledek převede na `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `zasadyZOdpovedi`.

**Čas a souběh:** Čistá funkce.

<a id="symbol-f8779e0142cda306"></a>
### `zasadyZOdpovedi`

**ID:** `SYMBOL-f8779e0142cda306` · **Druh:** funkce · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:64–94`

```dart
ZasadyOchranyDat? zasadyZOdpovedi(Object? data) {
```

**Účel:** Vyhodnotí tělo odpovědi serveru bez sítě (lze testovat samostatně).

**Vstupy:** `data: Object?`, obvykle dekódovaný JSON.

**Výstup:** `ZasadyOchranyDat`, nebo `null`, když odpověď nemá povinná pole.

**Postup:** Vyžaduje mapu s neprázdnými `title`, `version`, `updated` a seznamem `sections`. Každý oddíl musí být mapa; oddíl bez nadpisu i textu přeskočí, jinak chybějící část nahradí prázdným řetězcem. Bez jediného použitelného oddílu vrátí `null`. Jazyk `lang` převezme, chybějící nahradí prázdným řetězcem; `controller_name` a `controller_email` převede přes `_neprazdny`. Seznam oddílů je nemodifikovatelný.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Výjimky nevyhazuje; rozbitou odpověď hlásí jako `null`.

**Volající a návaznosti:** `ZasadyOchranyDatApiClient.nacti`; testy parsování a widgetu.

**Čas a souběh:** Čistá funkce.

<a id="symbol-8f094e751e0e4c80"></a>
### `jazykZasad`

**ID:** `SYMBOL-8f094e751e0e4c80` · **Druh:** funkce · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:97–98`

```dart
String jazykZasad(String languageCode) =>
```

**Účel:** Určí jazyk dotazu na zásady.

**Vstupy:** `languageCode: String` z jazyka aplikace.

**Výstup:** `cs`, `en` nebo `sk`.

**Postup:** Podporovaný kód vrátí beze změny, jiný nahradí `cs`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `nacti`; test jazyka dotazu.

**Čas a souběh:** Čistá funkce.

<a id="symbol-7b525bf504725e0c"></a>
### `ZasadyOchranyDatApiClient`

**ID:** `SYMBOL-7b525bf504725e0c` · **Druh:** třída · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:100–126`

```dart
class ZasadyOchranyDatApiClient {
```

**Účel:** REST klient endpointu zásad ochrany osobních údajů.

**Vstupy:** Pole `dio: Dio` (sdílený klient aplikace s adresou serveru).

**Výstup:** Instance s metodou `nacti`.

**Postup:** Obal jedné metody a konstanty cesty.

**Vedlejší účinky:** Síťový dotaz jen při zavolání `nacti`.

**Chyby a meze:** Viz `nacti`.

**Volající a návaznosti:** Widget `ZasadyOchranyDatObsah`; testy klienta.

**Čas a souběh:** Bez vlastního stavu.

<a id="symbol-0bc12f2976242e6a"></a>
### `ZasadyOchranyDatApiClient.new`

**ID:** `SYMBOL-0bc12f2976242e6a` · **Druh:** konstruktor · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:101–101`

```dart
ZasadyOchranyDatApiClient({required this.dio});
```

**Účel:** Konstruktor klienta.

**Vstupy:** Povinný pojmenovaný `dio`.

**Výstup:** Instance klienta.

**Postup:** Přiřadí pole.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widget zásad (`GetIt.instance<ApiClient>().dio`), testy (`Dio` s náhradním adaptérem).

**Čas a souběh:** Synchronní.

<a id="symbol-618c4cd8f5a1de0c"></a>
### `ZasadyOchranyDatApiClient.cesta`

**ID:** `SYMBOL-618c4cd8f5a1de0c` · **Druh:** statická konstanta · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:105–105`

```dart
static const String cesta = '/api/v1/app/privacy';
```

**Účel:** Relativní cesta endpointu zásad.

**Vstupy:** Bez vstupu.

**Výstup:** Řetězec `'/api/v1/app/privacy'`.

**Postup:** Statická konstanta.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `nacti`.

**Čas a souběh:** Konstanta při překladu.

<a id="symbol-9ce5edfccf49ddb6"></a>
### `ZasadyOchranyDatApiClient.nacti`

**ID:** `SYMBOL-9ce5edfccf49ddb6` · **Druh:** metoda · **Zdroj:** `mobile/lib/data/remote/zasady_ochrany_dat_api_client.dart:108–125`

```dart
Future<ZasadyVysledek> nacti(String languageCode) async {
```

**Účel:** Stáhne zásady ze serveru a výsledek převede na `ZasadyVysledek`. Nikdy nevyhazuje výjimku.

**Vstupy:** `languageCode: String`.

**Výstup:** `Future<ZasadyVysledek>`: `nacteno` se zásadami, `serverNeposkytuje`, nebo `nedostupne`.

**Postup:** Pošle `GET` na `cesta` s parametrem `lang` podle `jazykZasad`. Tělo vyhodnotí `zasadyZOdpovedi`; `null` znamená `nedostupne`, jinak `nacteno`. Výjimka `DioException` se stavem 404 dává `serverNeposkytuje`, jiná `DioException` nebo jakákoli jiná výjimka `nedostupne`.

**Vedlejší účinky:** Jeden síťový požadavek bez přihlašovací hlavičky navíc (případné hlavičky přidává sdílený klient).

**Chyby a meze:** Nerozlišuje druh chyby mimo 404; časový limit určuje sdílený klient. Nemá vlastní opakování.

**Volající a návaznosti:** Widget `_ZasadyOchranyDatObsahState._nacti`; testy klienta.

**Čas a souběh:** Asynchronní; každé volání je nový požadavek.


## Soubor `mobile/lib/presentation/widgets/zasady_ochrany_dat_obsah.dart`

Soubor má 175 řádků (SHA-256 obsahu v LF `e88b631ed805b41ecf3c8d422bda371b9e5579f5ce40356861fe76c2ee56377a`) a přidal ho commit `8f1f03814` (17. 11. 2026). Soubor nemá další deklarace. Texty rozhraní jsou v ARB (`privacyLoading`, `privacyErrorNotProvided`, `privacyErrorUnavailable`, `privacyRetry`, `privacyController`, `privacyVersionUpdated`) v češtině, angličtině a slovenštině.

**Platnost:** Kód repozitáře od `8f1f03814` (17. 11. 2026). Obsahuje ho APK 1.47.0+63, které projekt sestavil 17. 11. 2026 z revize `527494428`; u majitele bylo nainstalované po nasazení backendu 1.56.0 (instalace nahlášena 19. 11. 2026). APK 1.46.2+62 (`7b0b6e029`) nainstalované 17. 11. 2026 tento kód nemá.

<a id="symbol-5295fde0ef8c373a"></a>
### `ukazZasadyOchranyDat`

**ID:** `SYMBOL-5295fde0ef8c373a` · **Druh:** funkce · **Zdroj:** `mobile/lib/presentation/widgets/zasady_ochrany_dat_obsah.dart:10–25`

```dart
Future<void> ukazZasadyOchranyDat(BuildContext context) {
```

**Účel:** Otevře dialog „Zásady ochrany osobních údajů“ s obsahem načteným ze serveru.

**Vstupy:** `context: BuildContext`.

**Výstup:** `Future<void>`, který skončí zavřením dialogu.

**Postup:** Zobrazí `AlertDialog` s titulkem `aboutPrivacyPolicy`, posouvatelným obsahem `ZasadyOchranyDatObsah` a tlačítkem zavření s textem `MaterialLocalizations.closeButtonLabel`.

**Vedlejší účinky:** Otevře dialog; samotné načtení provede obsah.

**Chyby a meze:** Bez vlastní obsluhy chyb; chyby řeší obsah dialogu.

**Volající a návaznosti:** Nastavení (`settings_page.dart`, dlaždice zásad: `onTap: () => ukazZasadyOchranyDat(context)`).

**Čas a souběh:** Dialog žije, dokud ho uživatel nezavře.

<a id="symbol-5a2336e446a82ad5"></a>
### `ZasadyOchranyDatObsah`

**ID:** `SYMBOL-5a2336e446a82ad5` · **Druh:** třída · **Zdroj:** `mobile/lib/presentation/widgets/zasady_ochrany_dat_obsah.dart:30–38`

```dart
class ZasadyOchranyDatObsah extends StatefulWidget {
```

**Účel:** Widget obsahu zásad: načte zásady ze serveru a zobrazí je, nebo zobrazí viditelný důvod chyby se záložním textem.

**Vstupy:** Nepovinná funkce `nacti` (`Future<ZasadyVysledek> Function(String languageCode)?`) pro testy.

**Výstup:** `StatefulWidget`.

**Postup:** Vytvoří stav `_ZasadyOchranyDatObsahState`.

**Vedlejší účinky:** Žádné vlastní.

**Chyby a meze:** Viz stav.

**Volající a návaznosti:** Dialog `ukazZasadyOchranyDat`; testy widgetu.

**Čas a souběh:** Viz stav.

<a id="symbol-fb98ceebf4b891ba"></a>
### `ZasadyOchranyDatObsah.new`

**ID:** `SYMBOL-fb98ceebf4b891ba` · **Druh:** konstruktor · **Zdroj:** `mobile/lib/presentation/widgets/zasady_ochrany_dat_obsah.dart:31–31`

```dart
const ZasadyOchranyDatObsah({super.key, this.nacti});
```

**Účel:** Konstruktor widgetu obsahu.

**Vstupy:** `key` a nepovinná `nacti`.

**Výstup:** Instance widgetu.

**Postup:** `const` konstruktor.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Dialog, testy.

**Čas a souběh:** Synchronní.

<a id="symbol-21b6265097ee458f"></a>
### `ZasadyOchranyDatObsah.createState`

**ID:** `SYMBOL-21b6265097ee458f` · **Druh:** metoda · **Zdroj:** `mobile/lib/presentation/widgets/zasady_ochrany_dat_obsah.dart:37–37`

```dart
State<ZasadyOchranyDatObsah> createState() => _ZasadyOchranyDatObsahState();
```

**Účel:** Vytvoří stav widgetu.

**Vstupy:** Bez parametrů.

**Výstup:** `_ZasadyOchranyDatObsahState`.

**Postup:** Výrazová metoda.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Flutter.

**Čas a souběh:** Jednou za vložení widgetu do stromu.

<a id="symbol-d5a612629aedbc8a"></a>
### `_ZasadyOchranyDatObsahState`

**ID:** `SYMBOL-d5a612629aedbc8a` · **Druh:** třída · **Zdroj:** `mobile/lib/presentation/widgets/zasady_ochrany_dat_obsah.dart:40–175`

```dart
class _ZasadyOchranyDatObsahState extends State<ZasadyOchranyDatObsah> {
```

**Účel:** Stav obsahu zásad: výsledek posledního načtení a příznak, že načtení už začalo.

**Vstupy:** Pole `_vysledek: ZasadyVysledek?` (`null` = načítá se) a `_spusteno`.

**Výstup:** Stav widgetu.

**Postup:** Metody níže: první načtení v `didChangeDependencies`, načtení a opakování v `_nacti`, formát data v `_datum`, vykreslení v `build`.

**Vedlejší účinky:** Síťový dotaz při načtení.

**Chyby a meze:** Viz metody.

**Volající a návaznosti:** Flutter.

**Čas a souběh:** Žije po dobu dialogu.

<a id="symbol-4fa3553465fd075d"></a>
### `_ZasadyOchranyDatObsahState.didChangeDependencies`

**ID:** `SYMBOL-4fa3553465fd075d` · **Druh:** metoda · **Zdroj:** `mobile/lib/presentation/widgets/zasady_ochrany_dat_obsah.dart:45–51`

```dart
void didChangeDependencies() {
```

**Účel:** Spustí první načtení zásad, jakmile je k dispozici jazyk aplikace.

**Vstupy:** Bez parametrů.

**Výstup:** void.

**Postup:** Po `super` jen jednou (příznak `_spusteno`) zavolá `_nacti()`; výsledek nečeká.

**Vedlejší účinky:** Spustí načtení.

**Chyby a meze:** Další změny závislostí (například jazyka) nové načtení nespustí.

**Volající a návaznosti:** Flutter po vložení do stromu a při změně závislostí.

**Čas a souběh:** Synchronní spuštění asynchronní práce.

<a id="symbol-5689626dbb891289"></a>
### `_ZasadyOchranyDatObsahState._nacti`

**ID:** `SYMBOL-5689626dbb891289` · **Druh:** metoda · **Zdroj:** `mobile/lib/presentation/widgets/zasady_ochrany_dat_obsah.dart:53–72`

```dart
Future<void> _nacti() async {
```

**Účel:** Načte zásady (poprvé i po klepnutí na „Zkusit znovu“).

**Vstupy:** Bez parametrů; jazyk z `Localizations.localeOf(context).languageCode`.

**Výstup:** `Future<void>`.

**Postup:** Když už je výsledek, nastaví `_vysledek` na `null` (znovu ukáže načítání). Pak použije testovací funkci `nacti`, jinak při registrovaném `ApiClient` v GetIt nového `ZasadyOchranyDatApiClient` nad jeho `dio`, jinak výsledek `nedostupne`. Výjimku převede na `nedostupne`. Výsledek uloží jen, když je widget ještě připojený (`mounted`).

**Vedlejší účinky:** Síťový dotaz; `setState`.

**Chyby a meze:** Bez registrovaného klienta hlásí chybu načtení. Během načítání se místo tlačítka „Zkusit znovu“ ukazuje stav načítání.

**Volající a návaznosti:** `didChangeDependencies`, tlačítko „Zkusit znovu“.

**Čas a souběh:** Asynchronní.

<a id="symbol-d89f0ede909f2242"></a>
### `_ZasadyOchranyDatObsahState._datum`

**ID:** `SYMBOL-d89f0ede909f2242` · **Druh:** metoda · **Zdroj:** `mobile/lib/presentation/widgets/zasady_ochrany_dat_obsah.dart:74–82`

```dart
String _datum(String surove, String localeName) {
```

**Účel:** Zformátuje datum úpravy zásad podle jazyka aplikace.

**Vstupy:** `surove: String` (`YYYY-MM-DD`) a `localeName`.

**Výstup:** Datum ve tvaru `DateFormat.yMMMd(localeName)`, nebo původní text.

**Postup:** `DateTime.tryParse`; při neúspěchu parsování nebo formátování vrátí původní řetězec.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Výjimky nepropouští.

**Volající a návaznosti:** `build`.

**Čas a souběh:** Čistá funkce.

<a id="symbol-06a558d520600bb3"></a>
### `_ZasadyOchranyDatObsahState.build`

**ID:** `SYMBOL-06a558d520600bb3` · **Druh:** metoda · **Zdroj:** `mobile/lib/presentation/widgets/zasady_ochrany_dat_obsah.dart:85–174`

```dart
Widget build(BuildContext context) {
```

**Účel:** Vykreslí jeden ze tří stavů obsahu: načítání, chybu se zálohou, nebo načtené zásady.

**Vstupy:** `context`; `_vysledek`; texty `AppLocalizations`.

**Výstup:** Widget s klíčem `zasady_nacitani`, `zasady_zaloha`, nebo `zasady_nacteno`.

**Postup:** Bez výsledku: řádek s malým indikátorem a textem `privacyLoading`. Při stavu jiném než `nacteno` nebo bez zásad: důvod chyby barvou chyby a tučně (`privacyErrorNotProvided` u 404, jinak `privacyErrorUnavailable`, klíč `zasady_chyba`), krátký obecný text `privacyPolicyText` a tlačítko „Zkusit znovu“ (`privacyRetry`, klíč `zasady_znovu`). Při načtení: název, řádek `privacyVersionUpdated` s verzí a datem z `_datum`, každý oddíl (nadpis tučně, je-li neprázdný, a text) a nakonec oddíl `privacyController` se jménem a e-mailem správce jako `SelectableText`, pokud server aspoň jedno poslal.

**Vedlejší účinky:** Žádné kromě obsluhy tlačítka.

**Chyby a meze:** Texty zásad zobrazuje tak, jak je poslal server; obsah nekontroluje.

**Volající a návaznosti:** Flutter.

**Čas a souběh:** Při každém přestavění.
