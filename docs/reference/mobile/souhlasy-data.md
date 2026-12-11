# Mobilní souhlasy: klient, modely a repository

**F9 přezkum 25. října 2026:** aktuální rozsahy/aliasy a tematické změny jsou zdrojově aktualizované. Dřívější uvedené runtime výsledky zůstávají historické u svých původních snímků; nebyly zopakovány ani rozšířeny na současnou F9 větev. [Mobilní darování](../../technika/darovani-dat-mobil.md).

[Reference](../README.md) · [Mobilní souhlasy a připomínky](../../technika/souhlasy-mobil.md) · [Uživatelský návod](../../uzivatel/souhlasy.md)

Úplná reference uvedených modulů; související dokumentační ověření dohromady obsahuje 78 symbolů pěti celých souborů a 101 izolovaných kontrol.

## Modul `mobile/lib/data/remote/consents_api_client.dart`

<a id="symbol-49e9cba4220e7042"></a>
### `ConsentsApiClient`

**ID:** `SYMBOL-49e9cba4220e7042` · **Umístění:** `mobile/lib/data/remote/consents_api_client.dart:7`

```dart
class ConsentsApiClient
```

REST obálka pro stav, serverové texty, udělení a odvolání souhlasů. Používá předané Dio a společný prefix /api/v1/consents.

**Vstupy, výsledek, účinky a meze:** Nevlastní cache ani UI a sama nevkládá JWT; společné Dio/interceptory zajišťuje sestavení aplikace. Repository normalizuje odpovědi a navazuje místní zrcadla. Síťové chyby se šíří volajícímu.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-05f8e6324c549eeb"></a>
### `ConsentsApiClient.new`

**ID:** `SYMBOL-05f8e6324c549eeb` · **Umístění:** `mobile/lib/data/remote/consents_api_client.dart:8`

```dart
ConsentsApiClient({required this.dio})
```

Uchová povinné Dio pro všechny souhlasové požadavky.

**Vstupy, výsledek, účinky a meze:** Konstrukce neodesílá žádný požadavek ani neověřuje přihlášení. Instanci skládá injection a přebírá ConsentsRepository.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-5b2304d91b715661"></a>
### `ConsentsApiClient.getStates`

**ID:** `SYMBOL-5b2304d91b715661` · **Umístění:** `mobile/lib/data/remote/consents_api_client.dart:14`

```dart
Future<dynamic> getStates()
```

GET společné cesty vrátí response.data bez transformace.

**Vstupy, výsledek, účinky a meze:** Future\<dynamic> může obsahovat seznam, mapu nebo null. Neodvozuje granted ani lhůtu; to dělá repository. Chyba Dio se šíří.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-5c9e74a282918a5a"></a>
### `ConsentsApiClient.getTexts`

**ID:** `SYMBOL-5c9e74a282918a5a` · **Umístění:** `mobile/lib/data/remote/consents_api_client.dart:22`

```dart
Future<dynamic> getTexts({String locale = 'cs'})
```

GET /texts předává query locale (výchozí cs) a vrací surová data.

**Vstupy, výsledek, účinky a meze:** Jde o veřejný serverový katalog znění. Klient zde neověřuje dostupnost, hash ani druh odpovědi; getTexts repository použije parseConsentTexts.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-d32199a49169bd60"></a>
### `ConsentsApiClient.grant`

**ID:** `SYMBOL-d32199a49169bd60` · **Umístění:** `mobile/lib/data/remote/consents_api_client.dart:36`

```dart
Future<void> grant({
    required String purpose,
    required String version,
    String? locale,
    String? textHash,
  })
```

POST posílá purpose a verzi jako String; locale a text_hash přidá pouze při nenulovém neprázdném vstupu.

**Vstupy, výsledek, účinky a meze:** Mezery neořezává a verzi lokálně nevaliduje. Úspěšné tělo odpovědi ignoruje, vrací Future\<void>; aktuální stav se načítá zvlášť. Neodesílá source. Chyba serveru, včetně konfliktu verze, se šíří do UI.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-db773d950edc4b28"></a>
### `ConsentsApiClient.revoke`

**ID:** `SYMBOL-db773d950edc4b28` · **Umístění:** `mobile/lib/data/remote/consents_api_client.dart:55`

```dart
Future<void> revoke(
    String purpose, {
    bool potvrzujiVypnutiSberu = false,
  })
```

POST na cestu konkrétního účelu posílá potvrzuji_vypnuti_sberu=true pouze při výslovném parametru true, jinak data:null.

**Vstupy, výsledek, účinky a meze:** Výchozí false neobchází potvrzovací konflikt serveru. Purpose je vloženo do cesty bez dalšího ověření; známé klíče poskytuje UI. Nezpracovává dopad odpojení ani místní cache, chyby předává repository/dialogu.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

## Modul `mobile/lib/data/models/consent_info.dart`

Commit `69f326815` (16. 11. 2026; v APK od 1.46.2+62, u majitele nainstalovaného 17. 11. 2026) přidal do mapy `kNazvyUcelu` dva řádky s komentářem (ř. 80–83), takže definice od `LhutaObnoveni` dál jsou o 4 řádky níž. Jejich polohy níže platí pro HEAD `43f1128c8`; těla se nezměnila. Mapu popisuje [karta `kNazvyUcelu`](darovani-dat-vazby.md#field-5b658f979b9f01b8).

<a id="symbol-16a4ee42687cccc8"></a>
### `ConsentState`

**ID:** `SYMBOL-16a4ee42687cccc8` · **Umístění:** `mobile/lib/data/models/consent_info.dart:13–35`

```dart
class ConsentState
```

Přenosový stav jediného účelu: klíč, aktuálně granted, potřeba rozhodnutí a volitelná verze dřívějšího rozhodnutí.

**Vstupy, výsledek, účinky a meze:** Nemá vlastní I/O, hash ani celý text. needsReconsent může podle serverové větve platit i u neudělené integrace; komentář o omezení na granted není obecný invariant. Pole jsou final, stav vzniká parserem repository.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-d66fe24a7f5c6c75"></a>
### `ConsentState.new`

**ID:** `SYMBOL-d66fe24a7f5c6c75` · **Umístění:** `mobile/lib/data/models/consent_info.dart:15–20`

```dart
const ConsentState({
    required this.purpose,
    required this.granted,
    this.needsReconsent = false,
    this.version,
  })
```

Sestaví hodnotu se zadaným účelem a granted; needsReconsent má výchozí false, version null.

**Vstupy, výsledek, účinky a meze:** Bez validace kanonického účelu či kladnosti verze. Konstruktor neuděluje souhlas a nepřepíná zpracování.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-7e94492fe1f50660"></a>
### `ConsentStoppedPurpose`

**ID:** `SYMBOL-7e94492fe1f50660` · **Umístění:** `mobile/lib/data/models/consent_info.dart:37–61`

```dart
class ConsentStoppedPurpose
```

Popis účelu, jehož zpracování server označil za pozastavené po lhůtě: purpose, důvod a případně počet dnů po lhůtě.

**Vstupy, výsledek, účinky a meze:** Odlišuje pozastavení od explicitního odvolání. Třída sama neprovádí kontrolu serverového seznamu nezastavitelných účelů ani filtraci důvodu; normalizace leží v repository, zobrazení v C3 UI.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-5ff60743768e9848"></a>
### `ConsentStoppedPurpose.new`

**ID:** `SYMBOL-5ff60743768e9848` · **Umístění:** `mobile/lib/data/models/consent_info.dart:48–52`

```dart
const ConsentStoppedPurpose({
    required this.purpose,
    required this.duvod,
    this.dnuPoLhute,
  })
```

Uchová povinný účel a důvod s volitelnými dny po lhůtě.

**Vstupy, výsledek, účinky a meze:** dnuPoLhute je celé číslo dnů nebo null; constructor neomezuje záporné hodnoty. Žádná změna serveru nebo místního sběru.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-0e012fde5b23a95e"></a>
### `LhutaObnoveni`

**ID:** `SYMBOL-0e012fde5b23a95e` · **Umístění:** `mobile/lib/data/models/consent_info.dart:86–147`

```dart
class LhutaObnoveni
```

Souhrn serverové politiky lhůty: zapnutí, celkový počet dnů, seznamy zastavitelných a vyjmutých účelů a zbývající dny po účelech.

**Vstupy, výsledek, účinky a meze:** Čísla v dnech jsou převzatá ze serveru; třída neodečítá vlastní čas a nespouští zastavení. ZbyvaDnu je stav z okamžiku načtení, ne živý odpočet. Používají reconsent dialogy a plán připomínek.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-772cf29dbc859a70"></a>
### `LhutaObnoveni.new`

**ID:** `SYMBOL-772cf29dbc859a70` · **Umístění:** `mobile/lib/data/models/consent_info.dart:114–120`

```dart
const LhutaObnoveni({
    this.zapnuto = false,
    this.lhutaDnu,
    this.zastavitelne = const [],
    this.nikdyNezastavime = const [],
    this.zbyvaDnu = const {},
  })
```

Vytvoří lhůtový souhrn, výchozí vypnutý s null délkou a prázdnými kolekcemi.

**Vstupy, výsledek, účinky a meze:** Předané kolekce pouze uchová; constructor je sám nekopíruje. Parser vrací neměnné kolekce, přímý volající nese odpovědnost za hodnoty a vlastnictví.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-12dbd90313b85c4f"></a>
### `LhutaObnoveni.nejmeneDnu`

**ID:** `SYMBOL-12dbd90313b85c4f` · **Umístění:** `mobile/lib/data/models/consent_info.dart:139–143`

```dart
int? get nejmeneDnu
```

Při vypnuté politice nebo prázdné mapě vrací null, jinak nejmenší počet zbývajících dnů mezi jejími hodnotami.

**Vstupy, výsledek, účinky a meze:** Výsledek int? je minimum všech předaných účelů, nikoli pouze položek konkrétního dialogu. Neověřuje celkovou lhůtu ani kladnost; normalizátor záporné zbývající dny převádí na nulu.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-6d67090509acdb21"></a>
### `LhutaObnoveni.nejmeneDnu.@reduce:1`

**ID:** `SYMBOL-6d67090509acdb21` · **Umístění:** `mobile/lib/data/models/consent_info.dart:142–142`

```dart
(a, b)
```

Při redukci dvou celých hodnot dnů vybere menší.

**Vstupy, výsledek, účinky a meze:** Bez I/O nebo mutace; při rovnosti vrátí druhou stejně velkou hodnotu. Volá pouze neprázdná větev getteru nejmeneDnu.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-0a60ab564f06375d"></a>
### `LhutaObnoveni.maCoRict`

**ID:** `SYMBOL-0a60ab564f06375d` · **Umístění:** `mobile/lib/data/models/consent_info.dart:145–146`

```dart
bool get maCoRict
```

Vrací true, když je politika zapnutá, délka není null a mapa zbývajících dnů není prázdná.

**Vstupy, výsledek, účinky a meze:** Netestuje kladnost lhutaDnu ani zbývajících hodnot. Plánovač připomínek přidává vlastní kontrolu >0; true samo nezaručuje vznik připomínky.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-576ee6052046e67b"></a>
### `ConsentTextEntry`

**ID:** `SYMBOL-576ee6052046e67b` · **Umístění:** `mobile/lib/data/models/consent_info.dart:149–179`

```dart
class ConsentTextEntry
```

Jedno znění pro účel: titulek, tělo, volitelný serverový hash a per-purpose verze.

**Vstupy, výsledek, účinky a meze:** Text vlastní server; klient udržuje tuto načtenou hodnotu pro zobrazení a potvrzení. Hash zde nepřepočítává. Model sám neprokazuje právní platnost nebo odborné schválení textu.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-c183db76e2e52bb1"></a>
### `ConsentTextEntry.new`

**ID:** `SYMBOL-c183db76e2e52bb1` · **Umístění:** `mobile/lib/data/models/consent_info.dart:151–157`

```dart
const ConsentTextEntry({
    required this.purpose,
    required this.title,
    required this.body,
    this.textHash,
    this.version,
  })
```

Sestaví položku textu s povinným purpose/title/body a nepovinným textHash/version.

**Vstupy, výsledek, účinky a meze:** Bez ověření délky, neprázdnosti nebo souladu hash s textem. Tyto vlastnosti posuzují parser, UI a server při grant; bez zápisu.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-d09a0f5cf3d2f8be"></a>
### `ConsentTexts`

**ID:** `SYMBOL-d09a0f5cf3d2f8be` · **Umístění:** `mobile/lib/data/models/consent_info.dart:181–211`

```dart
class ConsentTexts
```

Katalog načtených znění s globální verzí, použitým jazykem a mapou položek.

**Vstupy, výsledek, účinky a meze:** Statická hodnota empty používá version:null, locale:cs a prázdnou mapu. Globální verze je fallback konkrétního účelu, nikoli automaticky verze všech znění. Stav není uživatelský souhlas.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-4d4899264bdfcd80"></a>
### `ConsentTexts.new`

**ID:** `SYMBOL-4d4899264bdfcd80` · **Umístění:** `mobile/lib/data/models/consent_info.dart:183–187`

```dart
const ConsentTexts({
    required this.version,
    required this.locale,
    required this.byPurpose,
  })
```

Uchová povinné parametry version, locale a byPurpose; version smí být null.

**Vstupy, výsledek, účinky a meze:** Mapu nekopíruje ani nezamyká. Jednotlivé entry mají final pole, ale samotná mapa z parseru zůstává měnitelná; žádná síťová operace.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-e51b1e1b88c6832a"></a>
### `ConsentTexts.isAvailable`

**ID:** `SYMBOL-e51b1e1b88c6832a` · **Umístění:** `mobile/lib/data/models/consent_info.dart:199–200`

```dart
bool get isAvailable
```

Vrací true při nenulové globální verzi a alespoň jedné položce.

**Vstupy, výsledek, účinky a meze:** Nevyžaduje kladnou globální verzi ani text pro požadovaný konkrétní účel. check musí navíc ověřit existenci byPurpose[purpose].

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-932d82e9a1c1c2ab"></a>
### `ConsentTexts.verzeUcelu`

**ID:** `SYMBOL-932d82e9a1c1c2ab` · **Umístění:** `mobile/lib/data/models/consent_info.dart:202–207`

```dart
int? verzeUcelu(String purpose)
```

Pro daný účel upřednostní entry.version, při chybění této hodnoty nebo celé entry vrátí globální version.

**Vstupy, výsledek, účinky a meze:** Výsledná int? je verze pro potvrzení pouze tehdy, existuje-li skutečně zobrazený text. Návrat globálu pro neexistující účel není důkazem dostupnosti jeho znění.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-2d94ace626e625d9"></a>
### `parseConsentTexts`

**ID:** `SYMBOL-2d94ace626e625d9` · **Umístění:** `mobile/lib/data/models/consent_info.dart:213–247`

```dart
ConsentTexts parseConsentTexts(dynamic raw, {String fallbackLocale = 'cs'})
```

Ze serverové mapy načte globální verzi, použitý jazyk a použitelné položky purposes; nemapový vstup nebo exact available:false vrací empty.

**Vstupy, výsledek, účinky a meze:** Locale přebírá jako neprázdný String bez trim, jinak fallbackLocale. title/body převádí přes toString; položku zahodí pouze pokud jsou oba prázdné. Globální verze nemá kontrolu >=1, per-purpose ji má. Neplatné druhy se často vynechají, ale NaN/Infinity při převodu verze mohou vyvolat UnsupportedError. Záměr tolerantního parsování neznamená záruku nulových výjimek.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-523458d55f6bfdea"></a>
### `parseConsentTexts.@forEach:1`

**ID:** `SYMBOL-523458d55f6bfdea` · **Umístění:** `mobile/lib/data/models/consent_info.dart:227–244`

```dart
(key, value)
```

Zpracuje jednu dvojici purposes: vyžaduje neprázdný String klíč a Map hodnotu, vytvoří entry a uloží ji pod klíčem.

**Vstupy, výsledek, účinky a meze:** Prázdné title i body znamenají přeskočení; whitespace zůstává. Hash musí být neprázdný String. Per-purpose bool nebo číslo <1 přejde na null, tedy globální fallback. Klíč neověřuje proti kanonickým účelům.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-dac3f2863b2c461d"></a>
### `_asInt`

**ID:** `SYMBOL-dac3f2863b2c461d` · **Umístění:** `mobile/lib/data/models/consent_info.dart:249–260`

```dart
int? _asInt(dynamic value)
```

Převede int přímo, double pomocí round a oříznutý String nejprve přes int.tryParse, potom double.tryParse a round.

**Vstupy, výsledek, účinky a meze:** Jiné typy včetně bool nebo nečíselný text vrací null. Desetinná verze se zaokrouhlí, nikoli ořízne; nekonečno/NaN při round vyhodí chybu. Helper používá globální i per-purpose parser textů.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

## Modul `mobile/lib/data/repositories/consents_repository.dart`

<a id="symbol-df1db247180b8dc2"></a>
### `ConsentsRepository`

**ID:** `SYMBOL-df1db247180b8dc2` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:12`

```dart
class ConsentsRepository
```

Spojuje REST souhlasy s normalizací odpovědí a místním zrcadlem svolení pro automatickou diagnostiku a hlášení pádů.

**Vstupy, výsledek, účinky a meze:** Vlastní apiClient a volitelnou funkci crashConsentMirror. Server zůstává autoritou, místní zrcadla slouží telefonním službám. Počítání potřeb obnovy a obrazovky navazují přes ConsentSnapshot; repository sama neotevírá dialog.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-9dab5a4141bb994a"></a>
### `ConsentsRepository.new`

**ID:** `SYMBOL-9dab5a4141bb994a` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:13`

```dart
ConsentsRepository({
    required this.apiClient,
    Future<void> Function(bool granted)? crashConsentMirror,
  }) : _crashConsentMirror = crashConsentMirror
```

Uchová klienta a volitelný crash mirror; při null použije singleton CrashReporter.

**Vstupy, výsledek, účinky a meze:** Bez počátečního čtení serveru či cache. Alternativní mirror dovoluje izolované ověření, není samostatným souhlasem.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-e2c017a0fcd12457"></a>
### `ConsentsRepository.getStates`

**ID:** `SYMBOL-e2c017a0fcd12457` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:28`

```dart
Future<List<ConsentState>> getStates()
```

Vrátí states z getSnapshot, takže všechny volající sdílejí jednu cestu parsování a aktualizace místních zrcadel.

**Vstupy, výsledek, účinky a meze:** Jeden GET a navazující mirror operace; nelze považovat za čistou funkci bez vedlejších účinků. Chyby hlavního načtení/parsování se šíří.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-bc7a80393e5dcdfa"></a>
### `ConsentsRepository.getSnapshot`

**ID:** `SYMBOL-bc7a80393e5dcdfa` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:34`

```dart
Future<ConsentSnapshot> getSnapshot()
```

Jedním GET získá surový stav, normalizuje souhlasy, postupně zrcadlí diagnostiku a crash a potom sestaví states/stopped/lhuta.

**Vstupy, výsledek, účinky a meze:** Chybějící účel v úspěšné odpovědi zrcadlí false. any(granted) je nezávislé na pořadí duplicit; getGrantedMap později přebírá poslední položku, což může vytvořit rozpor. Chyba HTTP před zrcadlením ho nemění. Diagnostický mirror se awaituje bez vlastního timeoutu; crash má 3s strop. Chyba pozdějšího parseru může nastat až po těchto účincích.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-00f8f5bcbc327023"></a>
### `ConsentsRepository.getSnapshot.@any:1`

**ID:** `SYMBOL-00f8f5bcbc327023` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:48`

```dart
(s)
```

Vyhledá alespoň jeden udělený stav s účelem ErrorTelemetry.consentPurpose.

**Vstupy, výsledek, účinky a meze:** Výsledek bool jde do diagnostického mirroru. Jiný účel ani stav pouze needsReconsent nestačí; duplicitní false položka nevyruší existující true.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-d12688cfa639f947"></a>
### `ConsentsRepository.getSnapshot.@any:2`

**ID:** `SYMBOL-d12688cfa639f947` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:53`

```dart
(s)
```

Vyhledá alespoň jeden granted stav pro crash_reports a předá výsledek crash mirroru.

**Vstupy, výsledek, účinky a meze:** Chybějící účel znamená false. Posuzuje jen normalizovaný seznam, nikoli vlastní serverovou kontrolu dostupnosti nebo lhůty.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-cde64176aa9ce9e8"></a>
### `ConsentsRepository.getTexts`

**ID:** `SYMBOL-cde64176aa9ce9e8` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:62`

```dart
Future<ConsentTexts> getTexts({String locale = 'cs'})
```

Načte serverové texty pro locale a vrátí parseConsentTexts s tímto locale jako fallbackem.

**Vstupy, výsledek, účinky a meze:** Nemá místní kopii právních textů ani cache. Síťové a nezachycené parserové chyby se šíří; ReconsentService je ve svém volání zachytává.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-8805d04fdf5be510"></a>
### `ConsentsRepository.getGrantedMap`

**ID:** `SYMBOL-8805d04fdf5be510` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:69`

```dart
Future<Map<String, bool>> getGrantedMap()
```

Převede plný stav z getStates na mapu purpose→granted.

**Vstupy, výsledek, účinky a meze:** Pořadí duplicit rozhoduje: poslední stejný klíč přepíše předchozí. Předtím již proběhla obě any zrcadla přes getSnapshot. Chybějící účely se do mapy nedoplňují; UI je může vyhodnotit jako false.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-ce186b673c756f4d"></a>
### `ConsentsRepository.grant`

**ID:** `SYMBOL-ce186b673c756f4d` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:85`

```dart
Future<void> grant(
    String purpose, {
    required String version,
    String? locale,
    String? textHash,
  })
```

Vyčká na úspěšný API grant a pro účel diagnostiky nebo crash pak aktualizuje odpovídající mirror na true.

**Vstupy, výsledek, účinky a meze:** Předává version/locale/textHash beze změny. Selhání serveru se šíří a lokální grant se neprovede. Chybu mirrorů zachytí jejich obálky, takže nezvrátí již potvrzený serverový výsledek. Jiný účel nemá tyto místní následky.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-2eff5cb215e66758"></a>
### `ConsentsRepository.revoke`

**ID:** `SYMBOL-2eff5cb215e66758` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:107`

```dart
Future<void> revoke(
    String purpose, {
    bool potvrzujiVypnutiSberu = false,
  })
```

Po úspěšném API revoke nastaví příslušný mirror false; u diagnostiky navíc požádá ErrorTelemetry o smazání serverové historie.

**Vstupy, výsledek, účinky a meze:** PotvrzujiVypnutiSberu předává beze změny, výchozí false. Chybu dodatečného purge pouze loguje. HTTP chyba před návratem nevyvolá lokální odvolání. Samotný výmaz diagnostiky neznamená stejnou operaci jako změna souhlasu; zde navazuje na úspěšný revoke.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-0dce9ce008ee3723"></a>
### `ConsentsRepository._syncCrashConsent`

**ID:** `SYMBOL-0dce9ce008ee3723` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:148`

```dart
Future<void> _syncCrashConsent(bool granted)
```

Vyvolá injektovanou funkci nebo CrashReporter.updateConsent a čeká nejvýše tři sekundy.

**Vstupy, výsledek, účinky a meze:** Exception/timeout loguje a dokončí bez chyby. Timeout nezruší původní Future, takže nelze z návratu odvodit ukončení všech jeho účinků. Neprovádí další GET ani změnu jiných účelů.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-8303b5498513f6e0"></a>
### `ConsentsRepository._syncDiagnosticsConsent`

**ID:** `SYMBOL-8303b5498513f6e0` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:163`

```dart
Future<void> _syncDiagnosticsConsent(bool granted)
```

Předá granted do ErrorTelemetry.updateConsentCache a awaituje dokončení.

**Vstupy, výsledek, účinky a meze:** Chybu zachytí do debug logu. Nemá vlastní timeout; čekající závislost může zadržet getSnapshot/grant/revoke. Skutečný úklid místní fronty provádí navazující ErrorTelemetry, nikoli tato obálka přímo.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-2d36fc6c420066e2"></a>
### `ConsentSnapshot`

**ID:** `SYMBOL-2d36fc6c420066e2` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:175`

```dart
class ConsentSnapshot
```

Jedna odpověď pro UI spojující seznam souhlasů, seznam pozastavených účelů a lhůtovou politiku.

**Vstupy, výsledek, účinky a meze:** Seznamy patří témuž HTTP výsledku. Stav není transakční zámek proti pozdější změně serveru. Žádné vlastní parsování nebo mutace.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-9ca6ff94528a4300"></a>
### `ConsentSnapshot.new`

**ID:** `SYMBOL-9ca6ff94528a4300` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:185`

```dart
const ConsentSnapshot({
    required this.states,
    required this.stopped,
    this.lhuta = const LhutaObnoveni(),
  })
```

Uchová states a stopped; chybějící lhuta má výchozí vypnutou LhutaObnoveni.

**Vstupy, výsledek, účinky a meze:** Konstruktor pouze drží předané kolekce, nekopíruje je ani nevaliduje vzájemnou konzistenci. Používá getSnapshot.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-d3d8b723294b171d"></a>
### `parseLhutaProTest`

**ID:** `SYMBOL-d3d8b723294b171d` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:202`

```dart
LhutaObnoveni parseLhutaProTest(dynamic raw)
```

Zpřístupní soukromý normalizátor lhůty pro testy bez další transformace.

**Vstupy, výsledek, účinky a meze:** Výstup a chyby jsou totožné s _normalizeLhuta; @visibleForTesting je vývojářská anotace, nikoli alternativní běhové pravidlo.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-c072e6e7fb73ce8e"></a>
### `_normalizeLhuta`

**ID:** `SYMBOL-c072e6e7fb73ce8e` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:219`

```dart
LhutaObnoveni _normalizeLhuta(dynamic raw)
```

Povolí lhůtový blok jen při Map raw, Map lhuta a přesném zapnuto:true; jinak vrací vypnutý model.

**Vstupy, výsledek, účinky a meze:** Délku přebírá jako int nebo num.toInt, string čísla ignoruje. Zbyva_dnu přijímá numerické hodnoty, ořezává desetiny a záporné nahradí nulou; klíče převádí na String. Seznamy filtruje helperem, výstupní mapu/seznamy zamyká. NaN/Infinity může při toInt vyhodit chybu; celkovou délku neomezuje na kladnou.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-18f1a6fcbac82ff9"></a>
### `_normalizeLhuta.seznam`

**ID:** `SYMBOL-18f1a6fcbac82ff9` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:241`

```dart
List<String> seznam(dynamic x)
```

Z List vstupu vrátí pouze neprázdné String položky, jinak prázdný seznam.

**Vstupy, výsledek, účinky a meze:** Zachová pořadí, duplicity i whitespace; neověřuje kanonický seznam účelů. Výsledný seznam teprve volající obalí jako neměnný.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-332a8d99ed74e79e"></a>
### `_normalizeStopped`

**ID:** `SYMBOL-332a8d99ed74e79e` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:257`

```dart
List<ConsentStoppedPurpose> _normalizeStopped(dynamic raw)
```

Ze zastavene_ucely vybere mapy s neprázdným String purpose a neprázdným trimovaným důvodem a vytvoří neměnný seznam.

**Vstupy, výsledek, účinky a meze:** Dny přijímá jako int nebo num.toInt, jinak null; záporné dny neclampuje. Chybějící/seznamově neplatný blok znamená prázdný výsledek, nikoli potvrzení dostupnosti serveru. Žádný zápis.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-58a00b059c8a1dcf"></a>
### `_normalizeFull`

**ID:** `SYMBOL-58a00b059c8a1dcf` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:287`

```dart
List<ConsentState> _normalizeFull(dynamic raw)
```

Normalizuje null, přímý seznam nebo mapu. U mapy upřednostní první nenulové pole consents/items/data/results, pokud je seznamem; jinak interpretuje mapu jako účelové položky.

**Vstupy, výsledek, účinky a meze:** Seznamové položky vyžadují mapu a neprázdný purpose/key/name po toString. Každou převede helpery granted/needs/version. Neprovádí deduplikaci ani kanonický allowlist; u nesmluvní mapy může metadata vyložit jako účely. Neplatný typ vrátí prázdný seznam.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-2f76dba9b192080a"></a>
### `_normalizeFull.@forEach:1`

**ID:** `SYMBOL-2f76dba9b192080a` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:301`

```dart
(key, value)
```

V mapové alternativě vytvoří ConsentState pro každý neprázdný String klíč a hodnotu zpracuje třemi normalizátory.

**Vstupy, výsledek, účinky a meze:** Výstup zachová pořadí iterace a žádné jiné omezení klíčů. Na rozdíl od seznamové větve nečte purpose uvnitř hodnoty; účel je vnější klíč.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-c604e739e7f6d0f9"></a>
### `_needsReconsent`

**ID:** `SYMBOL-c604e739e7f6d0f9` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:334`

```dart
bool _needsReconsent(dynamic value)
```

Z mapy vybere needs_reconsent, při null needsReconsent; přijímá bool nebo řetězec rovný true po lowercase.

**Vstupy, výsledek, účinky a meze:** Neprovádí trim ani vazbu na granted. Číslo 1, jiné typy a neznámý řetězec vrací false; explicitní snake_case false má přednost před camelCase true.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-68a89a27a30e2a5c"></a>
### `_consentVersion`

**ID:** `SYMBOL-68a89a27a30e2a5c` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:343`

```dart
int? _consentVersion(dynamic value)
```

Z mapy načte version, při null consent_version; převede int, zaokrouhlený double nebo číselný trimovaný String.

**Vstupy, výsledek, účinky a meze:** Ponechá nulu i záporné číslo. Nekonečno/NaN může vyhodit UnsupportedError. Nemapový/nečíselný vstup vrátí null. Jde o dříve udělenou verzi, ne aktuální katalogový text.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.

<a id="symbol-4a38f71370f86bc7"></a>
### `_isGranted`

**ID:** `SYMBOL-4a38f71370f86bc7` · **Umístění:** `mobile/lib/data/repositories/consents_repository.dart:358`

```dart
bool _isGranted(dynamic value)
```

Rozpoznává booleany a řetězce granted/active/accepted/true; v mapě má přednost první nenulový boolean příznak, potom neprázdný status/state a nakonec granted_at bez revoked_at.

**Vstupy, výsledek, účinky a meze:** Řetězce lowercase bez trim. Neznámý neprázdný status vrací false i při granted_at; string true v poli granted není boolean a sám nestačí. Časy nekontroluje formátem, pouze null. Nepřistupuje k síti a nehodnotí pozastavení po lhůtě.

**Souvislosti:** [Mobilní cesta souhlasů](../../technika/souhlasy-mobil.md) propojuje načtení, místní zrcadla, rozhodnutí, limity dialogů a plánování. Serverové rozhodnutí a pozastavení vysvětluje [serverová část](../../technika/souhlasy-server.md). Samostatné [brány](../../technika/souhlasove-brany.md) určují přijetí operací; tato reference není důkazem doručení notifikací ani telefonního průchodu.
