# Správa souhlasů a stránka konkrétního znění

**F9 přezkum 25. října 2026:** aktuální rozsahy/aliasy a tematické změny jsou zdrojově aktualizované. Dřívější uvedené runtime výsledky zůstávají historické u svých původních snímků; nebyly zopakovány ani rozšířeny na současnou F9 větev. [Mobilní darování](../../technika/darovani-dat-mobil.md).

[Reference](../README.md) · [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md) · [Návod](../../uzivatel/souhlasy.md)

Úplné významové karty uvedených souborů; celá sada po doplnění F9 má 101 symbolů pěti modulů. 74 kontrol vykonalo vybrané původní řídicí metody a pomocníky s výslovnými náhradami závislostí. Vizuální stromy byly posouzeny staticky, bez Flutter renderu.

Aktualizace 26. října 2026: celý první modul Souhlasů má 34 zachovaných identit, šest přepínačů a dva odkazy darování včetně cyklu. Aktuální rozsahy a všechny osmipolové významy jsou níže; původní runtime důkazy zůstávají historické. Ostatní moduly tohoto dokumentu se nemění. [Vlastní hranice cyklu](../../technika/souhlasy-cyklus-a-verze.md) · [Doplňková pole cyklu](souhlasy-cyklus-pole.md).

## Modul `mobile/lib/presentation/pages/consents/consents_page.dart`

<a id="symbol-91738444c9a9f24c"></a>

### `_ConsentPurpose`

**ID:** `SYMBOL-91738444c9a9f24c` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:92–110` · **Současný běh:** NEPROVEDENO.

```dart
class _ConsentPurpose
```

**Účel:** Nese místní metadata jednoho účelu souhlasu.

**Postup a rozhodování:** Pět final polí tvoří klíč, ikonu, název, stručný popis a nullable cestu; nenulová cesta volí odkazovou kartu místo přepínače.

**Chyby a meze:** Osm položek UI není načtený právní katalog a metadata sama nic neudělují ani neodvolávají.

**Vstupy a předpoklady:** Čistý prototyp: `class _ConsentPurpose`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** Popis účelu _ConsentPurpose.

**Vedlejší účinky:** Pouze konstrukce hodnoty či stromu widgetů a registrace obsluh; samotná tato konstrukce nic neuděluje ani neodvolává.

**Volající a návaznosti:** Osm položek _kPurposes; _buildBody podle jejich metadata volí typ karty.

**Čas a souběh:** Synchronní datová třída. Její deklarace nespouští asynchronní práci; hodnoty pěti final polí dodá konstruktor a widgety je čtou při sestavení.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `87e87861ccdbc8b12d60fda5e8a228594db05487a198fda01ed784e214905ae9`.

<a id="symbol-0dcd403971c0f25c"></a>

### `_ConsentPurpose.new`

**ID:** `SYMBOL-0dcd403971c0f25c` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:93–99` · **Současný běh:** NEPROVEDENO.

```dart
const _ConsentPurpose({
    required this.key,
    required this.icon,
    required this.title,
    required this.description,
    this.cesta,
  })
```

**Účel:** Sestaví neměnný popis účelu s volitelnou vlastní stránkou.

**Postup a rozhodování:** Povinné key/icon/title/description a nepovinnou cesta přiřadí bez další validace.

**Chyby a meze:** Cesta neověřuje existenci route ani dosažitelnost přesné akce; oba darovací účely mají stejnou /donation.

**Vstupy a předpoklady:** Čistý prototyp: `const _ConsentPurpose({ required this.key, required this.icon, required this.title, required this.description, this.cesta, })`. Zachycený kontext vlastníka _ConsentPurpose.

**Výstup:** Const instance _ConsentPurpose.

**Vedlejší účinky:** Pouze konstrukce hodnoty či stromu widgetů a registrace obsluh; samotná tato konstrukce nic neuděluje ani neodvolává.

**Volající a návaznosti:** Osm const konstrukcí _kPurposes.

**Čas a souběh:** Synchronní const konstruktor při vytvoření metadat. Přiřadí předané hodnoty bez await, časovače nebo pozdějšího přepočtu; samotné vytvoření nečeká na server.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `672314f82911a30138afc9f2baa52f43a99073dc5fe50f079383ad2762bd6198`.

<a id="symbol-27500d324bdff477"></a>

### `ConsentsPage`

**ID:** `SYMBOL-27500d324bdff477` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:221–226` · **Současný běh:** NEPROVEDENO.

```dart
class ConsentsPage extends StatefulWidget
```

**Účel:** Představuje stavovou stránku Souhlasy a soukromí dat.

**Postup a rozhodování:** StatefulWidget vytváří _ConsentsPageState a sám neobsahuje souhlasová data.

**Chyby a meze:** Není službou právního posouzení nebo serverovou bezpečnostní bránou.

**Vstupy a předpoklady:** Čistý prototyp: `class ConsentsPage extends StatefulWidget`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** Typ StatefulWidget stránky.

**Vedlejší účinky:** Pouze konstrukce hodnoty či stromu widgetů a registrace obsluh; samotná tato konstrukce nic neuděluje ani neodvolává.

**Volající a návaznosti:** GoRouter /consents; dialog a pruh z appka_nebezi_cela.dart.

**Čas a souběh:** Synchronní konfigurace StatefulWidget. Životní cyklus načítání patří vytvořenému State, nikoli této datové konfiguraci widgetu.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `e378d9a546f2ce707b593fd3d011d16026a19695308b289da87486f1b6d2b65c`.

<a id="symbol-bc98f6b7c45a193a"></a>

### `ConsentsPage.new`

**ID:** `SYMBOL-bc98f6b7c45a193a` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:222–222` · **Současný běh:** NEPROVEDENO.

```dart
const ConsentsPage({super.key})
```

**Účel:** Vytvoří widget stránky Souhlasy.

**Postup a rozhodování:** Const konstruktor předá super.key; ostatní závislosti vznikají ve State.

**Chyby a meze:** Nepřebírá repository od volajícího a sám nezjišťuje stav sítě nebo účtu.

**Vstupy a předpoklady:** Čistý prototyp: `const ConsentsPage({super.key})`. Zachycený kontext vlastníka ConsentsPage.

**Výstup:** Const widget ConsentsPage.

**Vedlejší účinky:** Pouze konstrukce hodnoty či stromu widgetů a registrace obsluh; samotná tato konstrukce nic neuděluje ani neodvolává.

**Volající a návaznosti:** GoRouter /consents a přímé MaterialPageRoute z appka_nebezi_cela.dart.

**Čas a souběh:** Synchronní const konstruktor widgetu. Předá key do super; State a jeho initState vytvoří až Flutter při připojení widgetu do stromu.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `0b27918a9ee21c49e35951548922bfa54c0e295ad8305426b6463ea6c88a4baa`.

<a id="symbol-8457f00e7f1eb0ee"></a>

### `ConsentsPage.createState`

**ID:** `SYMBOL-8457f00e7f1eb0ee` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:225–225` · **Současný běh:** NEPROVEDENO.

```dart
State<ConsentsPage> createState()
```

**Účel:** Vytvoří nový řadič stavu stránky.

**Postup a rozhodování:** Vrátí _ConsentsPageState pro Flutter lifecycle.

**Chyby a meze:** Konstrukce State získá repository z getIt; neznamená úspěšné načtení souhlasů.

**Vstupy a předpoklady:** Čistý prototyp: `State<ConsentsPage> createState()`. Zachycený kontext vlastníka ConsentsPage.

**Výstup:** Nový _ConsentsPageState.

**Vedlejší účinky:** Konstrukce State a získání repository z getIt.

**Volající a návaznosti:** Flutter StatefulWidget lifecycle.

**Čas a souběh:** Synchronně vytvoří nový _ConsentsPageState. Jeho field inicializace včetně získání repository proběhne při konstrukci; metoda sama nečeká na snapshot.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `21f5fa745824ce3894c51809375b3fe716e2410afdb5cb5b3ce52f88d93044f0`.

<a id="symbol-ca8bd3a64a361bd5"></a>

### `_ConsentsPageState`

**ID:** `SYMBOL-ca8bd3a64a361bd5` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:228–814` · **Současný běh:** NEPROVEDENO.

```dart
class _ConsentsPageState extends State<ConsentsPage>
```

**Účel:** Řídí stav, obnovu, přepínače a odkazy Souhlasů.

**Postup a rozhodování:** Drží snapshotové mapy a seznam stopped, lokální cache textů, per-purpose busy a zvláštní busy pro nové znění; sestavuje odpovídající obsah.

**Chyby a meze:** Dvě darovací položky vedou na /donation, nikoli do _toggle. Cache textů se při každém _load sama nemaže a neexistuje account epoch v tomto State.

**Vstupy a předpoklady:** Čistý prototyp: `class _ConsentsPageState extends State<ConsentsPage>`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** State a strom správy souhlasů.

**Vedlejší účinky:** Zprostředkuje síťové operace, lokální zrcadla souhlasů, navigaci a dialogy přes jednotlivé metody.

**Volající a návaznosti:** ConsentsPage.createState.

**Čas a souběh:** Pole instance vznikají synchronně při konstrukci State a přežívají jeho rebuildy. Pozdější načítání a změny souhlasů mají vlastní Future; tato třída jako celek nemá společný zámek ani účetní generaci požadavků.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `fbda501c8aecf1fb4d350634201720e7a3f270aa6b63d066934d568e0f03a155`.

<a id="symbol-55781928152d2fde"></a>

### `_ConsentsPageState.initState`

**ID:** `SYMBOL-55781928152d2fde` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:251–254` · **Současný běh:** NEPROVEDENO.

```dart
void initState()
```

**Účel:** Zahájí první načtení při vložení State do stromu.

**Postup a rozhodování:** Zavolá super.initState a spustí _load bez await.

**Chyby a meze:** Samotné vytvoření stránky není důkaz platného snapshotu; případné další refresh cesty nejsou serializovány tímto krokem.

**Vstupy a předpoklady:** Čistý prototyp: `void initState()`. Zachycený kontext vlastníka _ConsentsPageState.

**Výstup:** void; _load běží asynchronně.

**Vedlejší účinky:** Spouští první _load, který čte serverový stav.

**Volající a návaznosti:** Flutter lifecycle State po vložení do stromu.

**Čas a souběh:** Synchronně zavolá super.initState a spustí _load bez await. Dokončení snapshotu proto nastane později v řízení _load a neblokuje návrat initState.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `64bad3394b2e68b83bba44ff286bcc2e0bf6a18d0e258944272641432a861bad`.

<a id="symbol-b7f5b898ed76b023"></a>

### `_ConsentsPageState._load`

**ID:** `SYMBOL-b7f5b898ed76b023` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:256–284` · **Současný běh:** NEPROVEDENO.

```dart
Future<void> _load()
```

**Účel:** Načte serverový snapshot a aktualizuje tři různé osy stavu.

**Postup a rozhodování:** Zapne loading a vymaže chybu; await getSnapshot a při mounted převezme granted, needsReconsent a stopped. Při chybě nastaví konkrétní text a vypne loading.

**Chyby a meze:** Neruší starší paralelní požadavek a nemá pořadový token. Repository může zrcadlit místní diagnostický/crash souhlas; tato cesta není čistě paměťové čtení.

**Vstupy a předpoklady:** Čistý prototyp: `Future<void> _load()`. Zachycený kontext vlastníka _ConsentsPageState.

**Výstup:** `Future<void>`, po dokončení změněný místní stav.

**Vedlejší účinky:** Serverový GET a nepřímé zrcadlení diagnostického/crash souhlasu přes repository; změny State.

**Volající a návaznosti:** initState, RefreshIndicator.onRefresh, tlačítko Zkusit znovu, _openReconsent po návratu a odkazový onTap po návratu.

**Čas a souběh:** Před try a prvním await synchronně přepne loading. Potom čeká na repository.getSnapshot; po úspěchu i v catch kontroluje mounted před setState. Nemá in-flight zámek ani generaci výsledků: souběžná volání mohou dokončit v jiném pořadí a starší výsledek přepsat novější.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `cd5dd45139a5f86f64eaf09f317e8ddae7419317ed3448a577a41a858c0fa075`.

<a id="symbol-7b7a45d96ed5fe75"></a>

### `_ConsentsPageState._load.@setState:1`

**ID:** `SYMBOL-7b7a45d96ed5fe75` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:257–260` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Přepne stránku do počátečního načítacího stavu.

**Postup a rozhodování:** Synchronní setState callback nastaví _loading=true a _error=null.

**Chyby a meze:** Sám žádné HTTP nevolá a nemaže cache _texty ani poslední mapy.

**Vstupy a předpoklady:** Čistý prototyp: `()`. Zachycený kontext vlastníka _ConsentsPageState._load.

**Výstup:** void callback pro setState.

**Vedlejší účinky:** Pouze popsaná synchronní mutace místního State uvnitř setState, bez vlastního HTTP.

**Volající a návaznosti:** První setState v _load před síťovým await.

**Čas a souběh:** Synchronní tělo prvního setState v _load, před síťovým await a mimo jeho try. Nastaví loading/error okamžitě; uvnitř callbacku není await ani vlastní mounted kontrola.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `014c704d574e59805d7d294b0f827ffdb61464e24215f1f380d58884e87da4ab`.

<a id="symbol-233f15f424665b5b"></a>

### `_ConsentsPageState._load.@setState:2`

**ID:** `SYMBOL-233f15f424665b5b` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:265–276` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Převezme úspěšný snapshot do State.

**Postup a rozhodování:** Z states vytvoří mapu purpose→granted, množinu needsReconsent, převezme snapshot.stopped a vypne loading.

**Chyby a meze:** Spouští se až po kontrole mounted v _load; chybějící purpose může následně zobrazit false, nikoli prokázané serverové odvolání.

**Vstupy a předpoklady:** Čistý prototyp: `()`. Zachycený kontext vlastníka _ConsentsPageState._load.

**Výstup:** void callback pro setState.

**Vedlejší účinky:** Pouze popsaná synchronní mutace místního State uvnitř setState, bez vlastního HTTP.

**Volající a návaznosti:** Úspěšná větev _load po kontrole mounted.

**Čas a souběh:** Synchronní tělo setState až po dokončení getSnapshot a rodičově kontrole mounted. Zapíše mapy, stopped a loading v jednom callbacku; další asynchronní krok v něm není.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `10bbf07a0db2ff23199ec7f67a98d1882115222be951b5f1fee1b1c12abdd1c5`.

<a id="symbol-77e7f376f8205665"></a>

### `_ConsentsPageState._load.@setState:3`

**ID:** `SYMBOL-77e7f376f8205665` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:279–282` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Zobrazí chybu posledního načítání.

**Postup a rozhodování:** Nastaví větu Souhlasy se nepodařilo načíst a _loading=false.

**Chyby a meze:** Nezjišťuje konkrétní příčinu sítě/účtu a nepotvrzuje stav staré mapy jako aktuální.

**Vstupy a předpoklady:** Čistý prototyp: `()`. Zachycený kontext vlastníka _ConsentsPageState._load.

**Výstup:** void callback pro setState.

**Vedlejší účinky:** Pouze popsaná synchronní mutace místního State uvnitř setState, bez vlastního HTTP.

**Volající a návaznosti:** Catch větev _load po kontrole mounted.

**Čas a souběh:** Synchronní chybový setState v catch _load, pouze pokud rodič po výjimce stále zjistí mounted. Nastaví chybu a ukončí loading bez await; nepředstavuje čekání na opravu spojení.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `1a4d9c7af1592cd6b10b9e34cc158516d77748d49667df2c1ff93c4066c4681a`.

<a id="symbol-59d68ddd0af2d6a4"></a>

### `_ConsentsPageState._currentLocale`

**ID:** `SYMBOL-59d68ddd0af2d6a4` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:287–293` · **Současný běh:** NEPROVEDENO.

```dart
String _currentLocale()
```

**Účel:** Zvolí jazyk požadavku na text a grant.

**Postup a rozhodování:** Vrátí `getIt<AppSettingsNotifier>`().locale.languageCode, při výjimce cs.

**Chyby a meze:** Jde o požadovaný jazyk; skutečný fallback textu serveru může být jiný.

**Vstupy a předpoklady:** Čistý prototyp: `String _currentLocale()`. Zachycený kontext vlastníka _ConsentsPageState.

**Výstup:** Kód jazyka jako String.

**Vedlejší účinky:** Čte lokální notifier přes getIt; bez vlastní síťové operace.

**Volající a návaznosti:** _verzeProGrant, _toggle při grant a _openReconsent při check.

**Čas a souběh:** Synchronně zjistí aktuální jazyk při volání. GetIt čtení i catch s fallbackem cs proběhnou bez await; dříve získaný výsledek se tím sám neaktualizuje při pozdější změně jazyka.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `117b0799967c4e3a062f47896b298941520697e16dc8c668a09cf456a796aa44`.

<a id="symbol-72abb0d5488aa9aa"></a>

### `_ConsentsPageState._verzeProGrant`

**ID:** `SYMBOL-72abb0d5488aa9aa` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:304–314` · **Současný běh:** NEPROVEDENO.

```dart
Future<String> _verzeProGrant(String purpose)
```

**Účel:** Zvolí serverovou verzi konkrétního účelu pro běžný přepínač.

**Postup a rozhodování:** Při nedostupné cache zkusí getTexts s aktuálním jazykem; potom verzeUcelu(purpose) převede na String, při null použije 5.0.

**Chyby a meze:** Pořadí je vlastní verze, globální verze serveru, lokální fallback. Výjimku načtení jen loguje. Nejde o právní znění ani hash skutečně přečteného textu.

**Vstupy a předpoklady:** Čistý prototyp: `Future<String> _verzeProGrant(String purpose)`. Zachycený kontext vlastníka _ConsentsPageState.

**Výstup:** `Future<String>` s vybranou verzí.

**Vedlejší účinky:** Případně GET textů, změna cache _texty a debug log při chybě.

**Volající a návaznosti:** _toggle pro value=true u šesti běžných přepínačů.

**Čas a souběh:** Při nedostupné cache čeká na getTexts a teprve pak vybere verzi účelu nebo fallback. Dostupnou cache používá bez nového síťového čekání; nemá expiraci, zámek společného načtení ani vlastní mounted kontrolu. Paralelní volání mohou cache naplnit v jiném pořadí.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `1dac08558d7496f4511f0839bb6854b767c1e465c261c478035811761482f9a8`.

<a id="symbol-654d2835b790d335"></a>

### `_ConsentsPageState._toggle`

**ID:** `SYMBOL-654d2835b790d335` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:316–394` · **Současný běh:** NEPROVEDENO.

```dart
Future<void> _toggle(String purpose, bool value)
```

**Účel:** Provede optimistickou změnu běžného souhlasového přepínače.

**Postup a rozhodování:** Stejný busy purpose ignoruje; uloží previous a optimistický stav. True volá grant s per-purpose verzí a jazykem, false potvrzované odvolání. Zrušení vrátí previous, chyba navíc vymaže textovou cache a ukáže describeApiError, finally vyčistí busy.

**Chyby a meze:** Tato metoda není callback darovacích odkazů. Výsledek grantu znovu neověřuje snapshotem a neřeší všechny souběžné změny jiného klienta.

**Vstupy a předpoklady:** Čistý prototyp: `Future<void> _toggle(String purpose, bool value)`. Zachycený kontext vlastníka _ConsentsPageState.

**Výstup:** `Future<void>` po pokusu o změnu.

**Vedlejší účinky:** Optimistický State, grant/revoke přes repository, potvrzovací dialog, při chybě snackbar a reset cache.

**Volající a návaznosti:** SwitchListTile.onChanged přes _buildBody.@callback:1.

**Čas a souběh:** Stejný purpose při členství v busy vrátí hned. Jinak před try optimisticky změní mapu a přidá busy. Pro grant čeká nejprve na verzi a pak na grant; pro revoke na potvrzovací helper. Obnovení UI při zrušení/chybě je pod mounted. Finally odstraní busy i po návratu nebo chybě, při unmounted přímo bez setState. Různé účely mohou běžet souběžně.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `88d8bf8812149d9241d928b6584aabb3ee3d0242d122d73d87a4cf1e2e52173c`.

<a id="symbol-bf57e9fc1e253087"></a>

### `_ConsentsPageState._toggle.@setState:1`

**ID:** `SYMBOL-bf57e9fc1e253087` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:320–323` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Provede okamžitou odezvu přepínače a označí rozpracovaný účel.

**Postup a rozhodování:** Do kopie _granted vloží purpose:value a do _busy přidá purpose.

**Chyby a meze:** Je to optimistický místní stav, nikoli potvrzený grant na serveru.

**Vstupy a předpoklady:** Čistý prototyp: `()`. Zachycený kontext vlastníka _ConsentsPageState._toggle.

**Výstup:** void callback; změna mapy a busy.

**Vedlejší účinky:** Pouze popsaná synchronní mutace místního State uvnitř setState, bez vlastního HTTP.

**Volající a návaznosti:** _toggle před try a před síťovou operací.

**Čas a souběh:** Synchronní první setState v _toggle před await a před try. Optimistická hodnota a busy se změní společně; předchozí kontrola busy v rodiči brání druhému rozběhu téhož purpose.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `bfb5fa55c8f66cbb7deb296a62a7c0bb39862fdb886320923463ad08a42bc772`.

<a id="symbol-dfb8dd58c4d3b33a"></a>

### `_ConsentsPageState._toggle.@setState:2`

**ID:** `SYMBOL-dfb8dd58c4d3b33a` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:352–352` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Vrátí přepínač po vědomém zrušení odvolání.

**Postup a rozhodování:** SetState callback obnoví previous pro stejný purpose.

**Chyby a meze:** Volající tuto větev nepovažuje za chybu a neposílá automatické potvrzení odvolání.

**Vstupy a předpoklady:** Čistý prototyp: `()`. Zachycený kontext vlastníka _ConsentsPageState._toggle.

**Výstup:** void callback; obnova previous.

**Vedlejší účinky:** Pouze popsaná synchronní mutace místního State uvnitř setState, bez vlastního HTTP.

**Volající a návaznosti:** _toggle při odvolano=false, tedy při zrušení potvrzení.

**Čas a souběh:** Synchronní rollback callback po await potvrzovacího helperu, když vrátí false a rodič ověří mounted. Obnoví previous; po návratu z této větve ještě proběhne rodičovo finally pro busy.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `eca71f3cd5581a640e089df56df34449f97d32e26d31b22477b559e6ac280c77`.

<a id="symbol-8a428ba90419bf6c"></a>

### `_ConsentsPageState._toggle.@setState:3`

**ID:** `SYMBOL-8a428ba90419bf6c` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:374–374` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Vrátí přepínač při chybě požadavku.

**Postup a rozhodování:** SetState callback obnoví previous; snackbar připravuje okolní catch samostatně.

**Chyby a meze:** Zpětný místní stav není potvrzením, že se po ztracené odpovědi nemohl serverový zápis uskutečnit.

**Vstupy a předpoklady:** Čistý prototyp: `()`. Zachycený kontext vlastníka _ConsentsPageState._toggle.

**Výstup:** void callback; obnova previous.

**Vedlejší účinky:** Pouze popsaná synchronní mutace místního State uvnitř setState, bez vlastního HTTP.

**Volající a návaznosti:** Catch větev _toggle.

**Čas a souběh:** Synchronní rollback callback v catch _toggle po selhání některého čekaného kroku, jen při mounted. Nečeká na serverový rollback a nevrací již dokončené vnější účinky.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `eca71f3cd5581a640e089df56df34449f97d32e26d31b22477b559e6ac280c77`.

<a id="symbol-2e3d1175e9f10a9d"></a>

### `_ConsentsPageState._toggle.@setState:4`

**ID:** `SYMBOL-2e3d1175e9f10a9d` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:389–389` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Uvolní busy stav po dokončení pokusu.

**Postup a rozhodování:** Synchronně odstraní purpose z _busy ve finally při mounted.

**Chyby a meze:** Po unmount se stejná mutace provede bez setState v okolní metodě; nejde o zrušení již odeslaného požadavku.

**Vstupy a předpoklady:** Čistý prototyp: `()`. Zachycený kontext vlastníka _ConsentsPageState._toggle.

**Výstup:** Vnitřní výraz remove vrací bool, kontext VoidCallback návrat zahodí.

**Vedlejší účinky:** Pouze popsaná synchronní mutace místního State uvnitř setState, bez vlastního HTTP.

**Volající a návaznosti:** Finally větev _toggle, pokud State stále mounted.

**Čas a souběh:** Synchronní odstranění purpose z busy v rodičově finally po úspěchu, zrušení nebo výjimce. Tento callback běží jen při mounted; při unmounted rodič mění množinu přímo a tento setState nepoužije.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `6dfe77747156d5684c09fb8aa536de0aa459f500f28987d4139a3ba06e0a0667`.

<a id="symbol-5b73cae246951dad"></a>

### `_ConsentsPageState._openReconsent`

**ID:** `SYMBOL-5b73cae246951dad` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:398–435` · **Současný běh:** NEPROVEDENO.

```dart
Future<void> _openReconsent()
```

**Účel:** Otevře uživatelem vyžádané nové znění souhlasů.

**Postup a rozhodování:** Odmítne druhé souběžné otevření, check(userInitiated:true) získá prompt; null má snackbar, jinak root Navigator otevře ReconsentPage. Po návratu při mounted znovu načte snapshot a nakonec uvolní příznak.

**Chyby a meze:** ReconsentService vybírá jen potřeby obnovy, ne libovolný aktuální grant. Výjimka v této větvi může skončit pouze debugPrint bez samostatného snackbaru.

**Vstupy a předpoklady:** Čistý prototyp: `Future<void> _openReconsent()`. Zachycený kontext vlastníka _ConsentsPageState.

**Výstup:** `Future<void>` po otevření/obnově nebo předčasném návratu.

**Vedlejší účinky:** Volá check(userInitiated: true), který obchází frekvenční preference služby. Repository při načtení snapshotu může zrcadlit diagnostické a crash souhlasy do místních úložišť. Otevírá root Navigator stránku a po návratu volá _load.

**Volající a návaznosti:** Potvrdit nové znění ve stopped kartě a Zobrazit nové znění v kartě needsReconsent.

**Čas a souběh:** In-flight příznak zablokuje další otevření; první setState je před try. Čeká na check(userInitiated: true), potom ověří mounted. Při promptu čeká na zavření root Navigator stránky, znovu kontroluje mounted a čeká na _load. Finally uvolní příznak i po předčasném návratu; při unmounted bez setState.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `23e796afd53fac7613f682761f953190e5469383c616c571073b5f3ec6e9fd28`.

<a id="symbol-692ebb2db9b48c37"></a>

### `_ConsentsPageState._openReconsent.@setState:1`

**ID:** `SYMBOL-692ebb2db9b48c37` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:400–400` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Označí otevření nového znění za rozpracované.

**Postup a rozhodování:** SetState nastaví _openingReconsent=true.

**Chyby a meze:** Není indikace úspěšného načtení textů nebo změny souhlasu.

**Vstupy a předpoklady:** Čistý prototyp: `()`. Zachycený kontext vlastníka _ConsentsPageState._openReconsent.

**Výstup:** void callback.

**Vedlejší účinky:** Pouze popsaná synchronní mutace místního State uvnitř setState, bez vlastního HTTP.

**Volající a návaznosti:** Začátek _openReconsent po kontrole _openingReconsent.

**Čas a souběh:** Synchronní první setState při vstupu do _openReconsent, ještě před čekáním na service.check a mimo jeho try. Nastaví příznak otevření bez vnitřního await.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `770f348012749eb3f09d8ec2d5622bed13fd6906e5092386f5160db3b0e55664`.

<a id="symbol-6e7d44a2a2c4a61e"></a>

### `_ConsentsPageState._openReconsent.@builder:1`

**ID:** `SYMBOL-6e7d44a2a2c4a61e` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:421–421` · **Současný běh:** NEPROVEDENO.

```dart
(_)
```

**Účel:** Sestaví cílovou stránku opětovného souhlasu.

**Postup a rozhodování:** Builder zachytí prompt a service a vrátí ReconsentPage.

**Chyby a meze:** Sám nerozhoduje o grantu a není důkazem skutečného vykreslení nebo přečtení textu.

**Vstupy a předpoklady:** Čistý prototyp: `(_)`. Zachycený kontext vlastníka _ConsentsPageState._openReconsent.

**Výstup:** Widget ReconsentPage.

**Vedlejší účinky:** Pouze konstrukce hodnoty či stromu widgetů a registrace obsluh; samotná tato konstrukce nic neuděluje ani neodvolává.

**Volající a návaznosti:** Builder MaterialPageRoute v _openReconsent.

**Čas a souběh:** Synchronní route builder vyvolaný Navigatorem při sestavování otevřené trasy. Použije zachycený prompt a vytvoří ReconsentPage; sám nečeká na síť ani na uživatelovo rozhodnutí.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `aca880de6a2c9736f622a6567d2a6cfee2383f7e12d449aef2f73fa56d6146eb`.

<a id="symbol-0e1f8ca9e494d326"></a>

### `_ConsentsPageState._openReconsent.@setState:2`

**ID:** `SYMBOL-0e1f8ca9e494d326` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:430–430` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Uvolní obsluhu nového znění po návratu či chybě.

**Postup a rozhodování:** SetState nastaví _openingReconsent=false při mounted.

**Chyby a meze:** Při unmount se příznak mění bez setState v okolním finally; nedochází k automatickému zrušení služby.

**Vstupy a předpoklady:** Čistý prototyp: `()`. Zachycený kontext vlastníka _ConsentsPageState._openReconsent.

**Výstup:** Vnitřní přiřazení má hodnotu false; kontext VoidCallback ji nepoužívá.

**Vedlejší účinky:** Pouze popsaná synchronní mutace místního State uvnitř setState, bez vlastního HTTP.

**Volající a návaznosti:** Finally _openReconsent při mounted.

**Čas a souběh:** Synchronní setState v finally _openReconsent, pokud State zůstává mounted. Uvolní příznak po návratu stránky, chybě či předčasném návratu; unmounted větev rodiče tuto closure nevolá.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `c2069baa474e605ff7e44760e368714a8a5845562ecd8580c27f79671edc3c4c`.

<a id="symbol-2d300a28e3a06bf7"></a>

### `_ConsentsPageState._zastavenaKarta`

**ID:** `SYMBOL-2d300a28e3a06bf7` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:445–514` · **Současný běh:** NEPROVEDENO.

```dart
Widget _zastavenaKarta(ThemeData theme)
```

**Účel:** Zobrazí serverem hlášené pozastavené účely.

**Postup a rozhodování:** Vykreslí errorContainer kartu, serverové důvody, názvy z _popisUcelu, text k alarmům a tlačítko potvrzení nového znění.

**Chyby a meze:** Pozastavení po lhůtě není odvolání. Karta vzniká jen pro neprázdný stopped; lokální text není nové ověření provozních příznaků serveru.

**Vstupy a předpoklady:** Čistý prototyp: `Widget _zastavenaKarta(ThemeData theme)`. Zachycený kontext vlastníka _ConsentsPageState.

**Výstup:** Widget Card pozastavených účelů.

**Vedlejší účinky:** Pouze konstrukce hodnoty či stromu widgetů a registrace obsluh; samotná tato konstrukce nic neuděluje ani neodvolává.

**Volající a návaznosti:** _buildBody jen pokud _zastavene není prázdné.

**Čas a souběh:** Synchronní sestavení karty z posledního snapshotu a aktuálního lokálního příznaku. Registruje odkaz na obsluhu nového znění, ale samotným buildem check ani navigaci nespustí; při dalším buildu se hodnoty čtou znovu.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `eb5c3e0a600bb610fdd0d936092fdc03a11dd739a135c3fc62d3fdf4c7884611`.

<a id="symbol-5d3b5d636321efa6"></a>

### `_ConsentsPageState._bezSouhlasuPanel`

**ID:** `SYMBOL-5d3b5d636321efa6` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:557–620` · **Současný běh:** NEPROVEDENO.

```dart
Widget _bezSouhlasuPanel(ThemeData theme, String purpose)
```

**Účel:** Vysvětlí trvalý stav běžného vypnutého souhlasu.

**Postup a rozhodování:** Použije dopadPro, případně přiznaný obecný fallback; zobrazí dopad a nenull prosbu.

**Chyby a meze:** Nejde o potvrzovací dialog odvolání a neukazuje se pod odkazovými darovacími kartami.

**Vstupy a předpoklady:** Čistý prototyp: `Widget _bezSouhlasuPanel(ThemeData theme, String purpose)`. Zachycený kontext vlastníka _ConsentsPageState.

**Výstup:** Widget Padding s panelem.

**Vedlejší účinky:** Pouze konstrukce hodnoty či stromu widgetů a registrace obsluh; samotná tato konstrukce nic neuděluje ani neodvolává.

**Volající a návaznosti:** _buildBody pro běžný účel bez uděleného souhlasu, nikoli odkazové karty.

**Čas a souběh:** Synchronní vytvoření vysvětlujícího panelu z parametrů a aktuálního lokálního stavu. Nečeká na aktuální serverovou odpověď a samo neobnovuje snapshot; změna se projeví až dalším sestavením.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `8055b915d83d406a56f30c2304f495bc6690191b29d76b1e8a54db2dbb9b23d4`.

<a id="symbol-d4893128944832ca"></a>

### `_ConsentsPageState._popisUcelu`

**ID:** `SYMBOL-d4893128944832ca` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:624–637` · **Současný běh:** NEPROVEDENO.

```dart
String _popisUcelu(String purpose)
```

**Účel:** Převede vybrané klíče pozastaveného účelu na místní název.

**Postup a rozhodování:** Switch má čtyři známé případy; ostatní vrátí doslovný purpose.

**Chyby a meze:** Darovací klíče zde nemají zvláštní překlad, takže mohou v kartě stopped zůstat technickým názvem.

**Vstupy a předpoklady:** Čistý prototyp: `String _popisUcelu(String purpose)`. Zachycený kontext vlastníka _ConsentsPageState.

**Výstup:** Místní název nebo nezměněný purpose String.

**Vedlejší účinky:** Pouze konstrukce hodnoty či stromu widgetů a registrace obsluh; samotná tato konstrukce nic neuděluje ani neodvolává.

**Volající a návaznosti:** _zastavenaKarta při výpisu jednotlivých snapshot.stopped účelů.

**Čas a souběh:** Synchronní převod klíče na místní popisek při každém zavolání. Neobsahuje await, časovač ani síťové dohledání neznámého účelu; neznámý klíč vrátí přímo.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `7f7dda06096aa57a0cec7507bfd5a8a3abe8315aa950c8f2b6074cadcd7777c0`.

<a id="symbol-944640e551929462"></a>

### `_ConsentsPageState.build`

**ID:** `SYMBOL-944640e551929462` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:640–648` · **Současný běh:** NEPROVEDENO.

```dart
Widget build(BuildContext context)
```

**Účel:** Obalí stránku hlavičkou a obnovou tahem.

**Postup a rozhodování:** Vrátí Scaffold s titulkem a RefreshIndicator(onRefresh:_load, child:_buildBody()).

**Chyby a meze:** Loading větev je Center; nelze slíbit dostupný posuvný refresh ve všech stavech a velikostech obsahu.

**Vstupy a předpoklady:** Čistý prototyp: `Widget build(BuildContext context)`. Zachycený kontext vlastníka _ConsentsPageState.

**Výstup:** Widget Scaffold.

**Vedlejší účinky:** Pouze konstrukce hodnoty či stromu widgetů a registrace obsluh; samotná tato konstrukce nic neuděluje ani neodvolává.

**Volající a návaznosti:** Flutter build lifecycle stránky.

**Čas a souběh:** Synchronní build Scaffold a registrace onRefresh. Flutter jej může volat opakovaně; samotný build nečeká na _load a refresh se spustí až příslušnou uživatelskou akcí.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `e127ac84e5c70b9e328d8bff37490a074ae57c3b51d15d4165f3154500fa1dc7`.

<a id="symbol-45bd3d2b813d1e15"></a>

### `_ConsentsPageState._buildBody`

**ID:** `SYMBOL-45bd3d2b813d1e15` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:650–813` · **Současný běh:** NEPROVEDENO.

```dart
Widget _buildBody()
```

**Účel:** Vybere loading, chybu nebo aktuální seznam Souhlasů.

**Postup a rozhodování:** Loading vrátí spinner, chyba seznam s opakováním. Obsah zobrazí stopped, úvod a potřeby obnovy; osm položek katalogu rozdělí na šest switchů a dva odkazy, přidá disclaimer.

**Chyby a meze:** Katalog není dynamický seznam všech serverových purpose. Stav neuděleno může vzniknout chybějícím klíčem; texty místních popisů nejsou serverové právní znění.

**Vstupy a předpoklady:** Čistý prototyp: `Widget _buildBody()`. Zachycený kontext vlastníka _ConsentsPageState.

**Výstup:** Widget načítání, chyby nebo obsahu.

**Vedlejší účinky:** Pouze konstrukce hodnoty či stromu widgetů a registrace obsluh; samotná tato konstrukce nic neuděluje ani neodvolává.

**Volající a návaznosti:** build jako child RefreshIndicator.

**Čas a souběh:** Synchronně vybere loading, error nebo seznam a z aktuálních polí sestaví widgety i obsluhy. Neprovádí během iterace síťové await. Callbacky zachycují příslušnou položku a běží až později; při dalším buildu se povolení podle busy vyhodnotí znovu.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `2e7ee8ce4a6983dc759a891aceeed3ce1b09819493168c5f5cc1d5f36a320fb3`.

<a id="symbol-11d78051d9718fce"></a>

### `_ConsentsPageState._buildBody.@callback:1`

**ID:** `SYMBOL-11d78051d9718fce` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:775–775` · **Současný běh:** NEPROVEDENO.

```dart
(v)
```

**Účel:** Předá novou hodnotu běžného přepínače řadiči.

**Postup a rozhodování:** Callback (v) zavolá _toggle(p.key,v) pro zachycenou položku.

**Chyby a meze:** Je při busy nahrazen null a nepatří dvěma položkám s cesta. Jednotlivé účely se mohou měnit souběžně.

**Vstupy a předpoklady:** Čistý prototyp: `(v)`. Zachycený kontext vlastníka _ConsentsPageState._buildBody.

**Výstup:** Obsluha je předána do void `ValueChanged<bool>` pro SwitchListTile.onChanged. Expresní tělo spustí `Future<void>` z _toggle, ale tento ovladač jeho dokončení nečeká a nepředává jej jako výsledek UI.

**Vedlejší účinky:** Spouští řízení změny běžného souhlasu.

**Volající a návaznosti:** SwitchListTile.onChanged, pokud purpose není v _busy.

**Čas a souběh:** Synchronní void onChanged při změně běžného přepínače spustí _toggle, ale na jeho Future nečeká. Rodič při sestavení nastavuje onChanged=null pro busy; _toggle navíc sám znovu kontroluje stejný purpose.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `4a47a126b6e0c300125e6766bfb1f233f6c1932475ec462802f5a326d13b0f79`.

<a id="symbol-ee644c9cd2802e74"></a>

### `maybeShowConsentIntro`

**ID:** `SYMBOL-ee644c9cd2802e74` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:824–869` · **Současný běh:** NEPROVEDENO.

```dart
Future<void> maybeShowConsentIntro(BuildContext context)
```

**Účel:** Nejvýše jednou podle zařízení zobrazí informativní úvod k soukromí.

**Postup a rozhodování:** Knihovní příznak _introInFlight v aktuálním isolate zabrání souběžnému otevření; true se nastaví před try. Prefs flag vrací včas; při mounted otevře dialog a po zavření včetně klepnutí mimo uloží true. Chyby jen loguje a finally příznak vrátí na false.

**Chyby a meze:** Není to grant nebo účetně oddělený doklad souhlasu. Při selhání zápisu prefs může být úvod znovu nabídnut; dialog sám nic neposílá serveru.

**Vstupy a předpoklady:** Čistý prototyp: `Future<void> maybeShowConsentIntro(BuildContext context)`. Další vstupy a pevné hodnoty popisuje postup.

**Výstup:** `Future<void>`, žádný grantový výsledek.

**Vedlejší účinky:** Čtení/zápis SharedPreferences, dialog a případná navigace; chyby jen loguje.

**Volající a návaznosti:** Dashboard._runConsentStartupChecks před maybeShowReconsent.

**Čas a souběh:** Příznak aktuálního isolate se nastaví před try a blokuje souběžný vstup. Čeká na SharedPreferences; již uložené true vrátí včas přes finally. Před dialogem kontroluje context.mounted, čeká na jeho zavření a pak na zápis true do prefs. Finally vždy uvolní příznak. Jde o značku zařízení, nikoli účetní zámek nebo grant.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `bb0679d07c74d65573a40e23404b0818f5a214dcc289d07127d56b8fe20fe619`.

<a id="ui-d5e6cf4bb538907a"></a>
**Otevření dialogu `UI-d5e6cf4bb538907a`** (`showDialog<void>`, `consents_page.dart:831`, vlastník `maybeShowConsentIntro`): **Spouštěč:** `maybeShowConsentIntro`, volaná z dashboardu po vykreslení první obrazovky po přihlášení; souběh hlídá `_introInFlight` a jednorázovost klíč `_kConsentIntroShownKey` v SharedPreferences (na zařízení). **Druh a obsah:** `showDialog<void>` „Soukromí a vaše data“: aplikace pracuje s citlivými zdravotními daty, k jejich zpracování potřebuje vědomý souhlas, sdílení je dobrovolné a odvolatelné v Nastavení a text nenahrazuje odbornou péči. **Volby:** „Rozumím“ dialog zavře, „Spravovat souhlasy“ ho zavře a otevře `/consents`. **Účinek a zrušení:** klíč se nastaví po každém zavření, tedy i klepnutím mimo. Dialog používání neblokuje a chyba se jen zaloguje.

<a id="symbol-33eec5f473e99568"></a>

### `maybeShowConsentIntro.@builder:1`

**ID:** `SYMBOL-33eec5f473e99568` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:833–860` · **Současný běh:** NEPROVEDENO.

```dart
(ctx)
```

**Účel:** Sestaví první informativní dialog o soukromí.

**Postup a rozhodování:** Vrátí AlertDialog s místním textem a volbami Rozumím a Spravovat souhlasy.

**Chyby a meze:** Dialog není právní text ze serveru ani požadavek na udělení některého účelu.

**Vstupy a předpoklady:** Čistý prototyp: `(ctx)`. Zachycený kontext vlastníka maybeShowConsentIntro.

**Výstup:** AlertDialog Widget.

**Vedlejší účinky:** Pouze konstrukce hodnoty či stromu widgetů a registrace obsluh; samotná tato konstrukce nic neuděluje ani neodvolává.

**Volající a návaznosti:** showDialog.builder v maybeShowConsentIntro.

**Čas a souběh:** Synchronní showDialog builder. Vytvoří AlertDialog a zachytí ctx do dvou tlačítek; může být sestaven znovu. Žádný zápis prefs neprovádí, na uzavření celého dialogu čeká rodič.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `2ce670140d2416e864c7f24c805efd0b9103b597a7ae9eecc8daf920e950d828`.

<a id="symbol-baa4892da0324957"></a>

### `maybeShowConsentIntro.@builder:1.@onPressed:1`

**ID:** `SYMBOL-baa4892da0324957` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:849–849` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Zavře informativní úvod tlačítkem Rozumím.

**Postup a rozhodování:** Navigator.of(ctx).pop() ukončí dialog.

**Chyby a meze:** Neposílá grant; prefs flag se zapisuje až po návratu showDialog v okolní funkci.

**Vstupy a předpoklady:** Čistý prototyp: `()`. Zachycený kontext vlastníka maybeShowConsentIntro.@builder:1.

**Výstup:** void; dialog se zavře.

**Vedlejší účinky:** Uzavření dialogu.

**Volající a návaznosti:** TextButton Rozumím v informativním dialogu.

**Čas a souběh:** Synchronní onPressed zavře dialog přes Navigator.pop a hned se vrátí. Rodičovo await showDialog může následně pokračovat zápisem prefs; callback samotný na tento zápis nečeká.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `971e93f10c41a5c16e3729d578d0d7a2fc2d458f1a5d38b25eb9d0037700efaa`.

<a id="symbol-2610a10ba2b6d9c3"></a>

### `maybeShowConsentIntro.@builder:1.@onPressed:2`

**ID:** `SYMBOL-2610a10ba2b6d9c3` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:853–856` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Po zavření úvodu požádá o přechod na Souhlasy.

**Postup a rozhodování:** Nejprve Navigator.of(ctx).pop(), pak ctx.push('/consents').

**Chyby a meze:** Používá kontext builderu po pop; skutečná navigace se při dokumentování neprováděla a nejde o souhlas se zpracováním.

**Vstupy a předpoklady:** Čistý prototyp: `()`. Zachycený kontext vlastníka maybeShowConsentIntro.@builder:1.

**Výstup:** void handler s požadavkem push po pop.

**Vedlejší účinky:** Uzavření dialogu a požadavek navigace na /consents.

**Volající a návaznosti:** FilledButton Spravovat souhlasy v informativním dialogu.

**Čas a souběh:** Synchronně nejprve zavře dialog a pak zavolá ctx.push(/consents). Vrácené navigační Future neawaituje. Rodič může po zavření informačního dialogu pokračovat zápisem prefs, aniž by čekal na návrat ze Souhlasů.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `9777bd3c833c81d17bb382765a810645464057576872ca2fe613dc1eed59841b`.

## Modul `mobile/lib/presentation/pages/consents/reconsent_page.dart`

<a id="symbol-cec5f6942371c05b"></a>
### `ReconsentPage`

**ID:** `SYMBOL-cec5f6942371c05b` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:48`

```dart
class ReconsentPage
```

Stránka konkrétních serverových znění, na nichž člověk samostatně rozhoduje po účelech.

**Vstupy, výsledek, účinky a meze:** Povinný prompt obsahuje texty a verze; volitelná repository/service dovolují explicitní závislosti. Oproti běžným přepínačům ukazuje celé tělo a grant předává zobrazený hash.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-92f4e76e914dfc86"></a>
### `ReconsentPage.new`

**ID:** `SYMBOL-92f4e76e914dfc86` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:49`

```dart
const ReconsentPage({
    super.key,
    required this.prompt,
    this.repository,
    this.service,
  })
```

Uchová key, prompt a nepovinnou repository/službu obnovy.

**Vstupy, výsledek, účinky a meze:** Bez načtení nového textu při konstrukci; zobrazuje předaný snapshot. Samotný prompt se v této stránce při konfliktu automaticky nenahradí.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-04dcfe5b05cff954"></a>
### `ReconsentPage.createState`

**ID:** `SYMBOL-04dcfe5b05cff954` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:62`

```dart
State<ReconsentPage> createState()
```

Vytvoří nový _ReconsentPageState.

**Vstupy, výsledek, účinky a meze:** Množiny rozhodnutých a právě odesílaných položek patří konkrétní instanci stránky.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-f78bbe769a792192"></a>
### `_ReconsentPageState`

**ID:** `SYMBOL-f78bbe769a792192` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:66`

```dart
class _ReconsentPageState
```

Vlastní repo/službu z widgetu nebo injection a množiny _decided/_busy podle účelu.

**Vstupy, výsledek, účinky a meze:** Prompt zůstává ve widgetu. Odděluje text celé původní nabídky od seznamu dosud nerozhodnutých položek. Serverové účinky probíhají přes _decide.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-ea942ffbab4df9bc"></a>
### `_ReconsentPageState._decide`

**ID:** `SYMBOL-ea942ffbab4df9bc` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:76`

```dart
Future<void> _decide(ReconsentItem item, {required bool grant})
```

Odmítne duplicitní busy/decided akci a pro položku provede grant se zobrazenou verzí/jazykem/hashem nebo potvrzované revoke.

**Vstupy, výsledek, účinky a meze:** Po úspěchu uloží místní markDecided, označí položku a ukáže výsledek. Po poslední položce zavře stránku, pokud lze pop. Zrušené odvolání ani chyba položku neoznačí; busy se uvolní v odpovídajících větvích. Pokud kontext zmizí, serverové rozhodnutí a místní markDecided již mohou být provedeny. Chybová věta UI o zachování dosavadního stavu není zárukou, že server necommitnul.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-21dcac660c35423c"></a>
### `_ReconsentPageState._decide.@setState:1`

**ID:** `SYMBOL-21dcac660c35423c` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:82`

```dart
()
```

Označí účel jako právě odesílaný.

**Vstupy, výsledek, účinky a meze:** Callback mění pouze stav stránky uvnitř _decide; neprovádí samostatný API požadavek. Přítomnost/nepřítomnost v UI není důkazem konečného serverového stavu po síťové chybě.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-ce29a08fa387feb1"></a>
### `_ReconsentPageState._decide.@setState:2`

**ID:** `SYMBOL-ce29a08fa387feb1` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:109`

```dart
()
```

Po zrušeném potvrzovacím dialogu uvolní busy.

**Vstupy, výsledek, účinky a meze:** Callback mění pouze stav stránky uvnitř _decide; neprovádí samostatný API požadavek. Přítomnost/nepřítomnost v UI není důkazem konečného serverového stavu po síťové chybě.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-f5b84b43fbcfb9ff"></a>
### `_ReconsentPageState._decide.@setState:3`

**ID:** `SYMBOL-f5b84b43fbcfb9ff` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:118`

```dart
()
```

Po úspěšné serverové akci a místní evidenci odstraní busy a přidá účel do rozhodnutých.

**Vstupy, výsledek, účinky a meze:** Callback mění pouze stav stránky uvnitř _decide; neprovádí samostatný API požadavek. Přítomnost/nepřítomnost v UI není důkazem konečného serverového stavu po síťové chybě.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-061ec5559694a650"></a>
### `_ReconsentPageState._decide.@setState:4`

**ID:** `SYMBOL-061ec5559694a650` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:140`

```dart
()
```

Při zachycené chybě uvolní busy a nechá položku nevyřízenou.

**Vstupy, výsledek, účinky a meze:** Callback mění pouze stav stránky uvnitř _decide; neprovádí samostatný API požadavek. Přítomnost/nepřítomnost v UI není důkazem konečného serverového stavu po síťové chybě.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-fcd318ca0bdd93f5"></a>
### `_ReconsentPageState._jenNeudelene`

**ID:** `SYMBOL-fcd318ca0bdd93f5` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:169`

```dart
bool get _jenNeudelene
```

Vrací true, když všechny položky původního promptu mají currentlyGranted=false.

**Vstupy, výsledek, účinky a meze:** Používá every; prázdný přímo vytvořený prompt by také dal true, běžná služba prázdný nevrací. Nehodnotí pouze _remaining, takže nadpis se po vyřízení části promptu nepřeklasifikuje.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-e3b72b673dfb3254"></a>
### `_ReconsentPageState._jenNeudelene.@every:1`

**ID:** `SYMBOL-e3b72b673dfb3254` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:179`

```dart
(i)
```

Pro každou položku vyhodnotí negaci currentlyGranted.

**Vstupy, výsledek, účinky a meze:** Podmínka popisuje stav při sestavení promptu, ne nový dotaz na backend.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-ae035d6fd1b54bb7"></a>
### `_ReconsentPageState._mix`

**ID:** `SYMBOL-ae035d6fd1b54bb7` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:181`

```dart
bool get _mix
```

Vrací true, když prompt obsahuje udělenou i neudělenou položku.

**Vstupy, výsledek, účinky a meze:** Nejprve vyloučí všechny neudělené, potom hledá alespoň jednu neudělenou. Používá původní prompt pro texty nadpisu/úvodu.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-ffd497c041ea4a2d"></a>
### `_ReconsentPageState._mix.@any:1`

**ID:** `SYMBOL-ffd497c041ea4a2d` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:182`

```dart
(i)
```

Najde neudělenou položku ve smíšeném promptu.

**Vstupy, výsledek, účinky a meze:** Bez I/O a změny rozhodnutí. Samotný výsledek není informace o důvodu needsReconsent.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-80a1dc5a81301532"></a>
### `_ReconsentPageState._nadpisObrazovky`

**ID:** `SYMBOL-80a1dc5a81301532` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:184`

```dart
String get _nadpisObrazovky
```

Volí Potřebujeme váš souhlas, Souhlasy k rozhodnutí nebo Souhlasy se změnily podle složení původního promptu.

**Vstupy, výsledek, účinky a meze:** Čistý český text pro AppBar. Rozlišuje chybějící rozhodnutí a obnovu, bez sítě nebo přepnutí funkcí.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-337746b9646761ec"></a>
### `_ReconsentPageState._nadpisKarty`

**ID:** `SYMBOL-337746b9646761ec` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:188`

```dart
String get _nadpisKarty
```

Volí nadpis úvodní karty pro všechny neudělené, smíšené nebo dříve udělené položky.

**Vstupy, výsledek, účinky a meze:** Používá stejné dvě podmínky jako nadpis stránky, ale jiné delší řetězce. Bez výpočtu serverové verze.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-01805c7cedcc8883"></a>
### `_ReconsentPageState._uvodniText`

**ID:** `SYMBOL-01805c7cedcc8883` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:194`

```dart
String _uvodniText()
```

Vysvětlí, zda souhlas chybí, změnil se nebo jde o obojí, a doplní společnou verzi pouze pokud ji lze uvést jednotně.

**Vstupy, výsledek, účinky a meze:** Odkazuje na právě předané serverové znění. Nezjišťuje současnou dostupnost senzoru, klinickou vhodnost nebo skutečný zdrojový stav na serveru.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-2180649c6be7cc38"></a>
### `_ReconsentPageState._remaining`

**ID:** `SYMBOL-2180649c6be7cc38` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:216`

```dart
List<ReconsentItem> get _remaining
```

Vrátí nový seznam položek promptu, jejichž účel není v _decided.

**Vstupy, výsledek, účinky a meze:** Pokud by se v promptu opakoval účel, rozhodnutí odstraní všechny jeho výskyty. Výsledek slouží k buildu a zavření po poslední akci.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-8b19bd9e075e4f81"></a>
### `_ReconsentPageState._remaining.@where:1`

**ID:** `SYMBOL-8b19bd9e075e4f81` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:217`

```dart
(i)
```

Ponechá položku pouze pokud její purpose není v množině místně rozhodnutých.

**Vstupy, výsledek, účinky a meze:** Identitou je účel, nikoli instance položky nebo samostatné číslo verze; běžný prompt má jeden text na účel.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-3a84806a0ee5aa30"></a>
### `_ReconsentPageState._kolikZbyva`

**ID:** `SYMBOL-3a84806a0ee5aa30` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:220`

```dart
static String _kolikZbyva(int dnu)
```

Převede celé dny na českou větu: <=0 Dnes je poslední den, 1 Zbývá poslední den, 2–4 Zbývají N dny, od 5 Zbývá N dní.

**Vstupy, výsledek, účinky a meze:** Čisté UI pravidlo, nikoli výpočet lhůty. Záporný údaj také zobrazí jako poslední den; skutečně pozastavené účely mají samostatný seznam.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-220b1e28cb643db4"></a>
### `_ReconsentPageState._nazev`

**ID:** `SYMBOL-220b1e28cb643db4` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:228`

```dart
static String _nazev(String purpose)
```

Převede známý účel pomocí kNazvyUcelu na český název, neznámý klíč vrátí doslova.

**Vstupy, výsledek, účinky a meze:** Používá lhůtová karta bez konkrétního serverového titulku. Není to validace účelu ani znění souhlasu.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-503187eae3c0725d"></a>
### `_ReconsentPageState._lhutaKarta`

**ID:** `SYMBOL-503187eae3c0725d` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:231`

```dart
Widget _lhutaKarta(ThemeData theme, LhutaObnoveni l)
```

Zobrazí celkovou délku, nejkratší zbývající čas a všechny zastavitelné účely, případně s jejich odpočtem.

**Vstupy, výsledek, účinky a meze:** Při nejkratším čase<=2 použije error barvu a timer, jinak oranžovou/schedule. Práh je naléhavost administrativy, ne zdravotní alarm. Seznam je politika, nikoli pouze čekající položky. Výroky o alarmech platí v kontextu automatické lhůty, nikoli záruky dodávky dat. Strom neprošel renderem.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-6d38117c3e14e54a"></a>
### `_ReconsentPageState._later`

**ID:** `SYMBOL-6d38117c3e14e54a` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:340`

```dart
void _later()
```

Zavře stránku, pouze pokud Navigator.canPop.

**Vstupy, výsledek, účinky a meze:** Neodesílá grant/revoke, neoznačuje položky jako rozhodnuté a nevrací už zapsané čítače zobrazení. Pokud nelze pop, nemění nic.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-5d6d4b6675f71ef4"></a>
### `_ReconsentPageState.build`

**ID:** `SYMBOL-5d6d4b6675f71ef4` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:345`

```dart
Widget build(BuildContext context)
```

Sestaví nadpis, úvodní kartu, případnou lhůtu, dosud nerozhodnuté položky a tlačítko Rozhodnu se později.

**Vstupy, výsledek, účinky a meze:** Prázdný zbytek zobrazí Hotovo. Všechny datové texty bere z promptu/stavu, při buildu nevolá HTTP. Obecné UI ujištění o nezávislosti alarmů nelze převzít jako záruku při výslovném odpojení či výpadku senzoru; reference stromu je statická.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-c62665478bb7c4a2"></a>
### `_ReconsentPageState._verzeVHlavicce`

**ID:** `SYMBOL-c62665478bb7c4a2` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:429`

```dart
String _verzeVHlavicce()
```

Sjednotí per-purpose verze původního promptu do množiny; jedinou společnou verzi zobrazí v závorce, jinak vrátí prázdný řetězec.

**Vstupy, výsledek, účinky a meze:** Nepoužívá slepě globální version. Při více různých číslech vysvětlení zůstává na jednotlivých kartách, takže nevytváří společnou neplatnou verzi.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-48798dc85897a4a0"></a>
### `_ReconsentPageState._buildItem`

**ID:** `SYMBOL-48798dc85897a4a0` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:439`

```dart
Widget _buildItem(ThemeData theme, ReconsentItem item)
```

Sestaví kartu účelu s titulkem serveru nebo fallbackem, verzí/dřívějším číslem, celým tělem a dvojicí rozhodovacích tlačítek.

**Vstupy, výsledek, účinky a meze:** Podle currentlyGranted rozliší Souhlasím s novým zněním/Odvolat a Souhlasím/Nesouhlasím. Obě tlačítka zakáže během busy účelu. Nevykresluje staré celé znění, pouze jeho případné číslo. Strom staticky zkontrolován.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-f3dfb5cc87a5b389"></a>
### `_ReconsentPageState._buildItem.@callback:1`

**ID:** `SYMBOL-f3dfb5cc87a5b389` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:480`

```dart
()
```

Předá konkrétní položku _decide s grant:true.

**Vstupy, výsledek, účinky a meze:** Zachová text, hash a verzi předaného item; nevytváří nové znění. Callback se nezapojí při busy.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-133984d32ee5997b"></a>
### `_ReconsentPageState._buildItem.@callback:2`

**ID:** `SYMBOL-133984d32ee5997b` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:489`

```dart
()
```

Předá konkrétní položku _decide s grant:false pro odvolání nebo odmítnutí.

**Vstupy, výsledek, účinky a meze:** Navazující potvrzovací dialog může akci zrušit. Neoznačuje položku přímo jako rozhodnutou.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-5a00602977d4dc69"></a>
### `maybeShowReconsent`

**ID:** `SYMBOL-5a00602977d4dc69` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:507`

```dart
Future<void> maybeShowReconsent(
  BuildContext context, {
  ReconsentService? service,
})
```

Chrání automatické otevření globálním _reconsentInFlight, načte prompt, eviduje zobrazení, spustí plán připomínek a pak otevře stránku.

**Vstupy, výsledek, účinky a meze:** MarkPromptShown i nečekané plánování nastávají před kontrolou mounted. Notifikace dostanou globální verzi a názvy všech lhuta.zastavitelne. Chyby loguje a finally vždy uvolní příznak; neposílá grant/revoke. Guard není trvalá preference.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-8c01ec3b368cdfa0"></a>
### `maybeShowReconsent.@builder:1`

**ID:** `SYMBOL-8c01ec3b368cdfa0` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:555`

```dart
(_)
```

Vytvoří stránku obnovy s nalezeným promptem a službou, která jej vybrala.

**Vstupy, výsledek, účinky a meze:** Builder root Navigator cesty nepřenačítá text a nemění místní čítače; ty byly zapsány před ním.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-19a35bc58b115bb8"></a>
### `maybeShowAppkaNecela`

**ID:** `SYMBOL-19a35bc58b115bb8` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:565`

```dart
Future<List<ConsentStoppedPurpose>> maybeShowAppkaNecela(
  BuildContext context, {
  ConsentsRepository? repository,
})
```

Načte samostatný snapshot pozastavení, při neprázdném seznamu získá globální verzi textů a zkusí jednorázový stavový dialog.

**Vstupy, výsledek, účinky a meze:** Chyba textů vede na verzi 0; chyba vnějšího bloku na prázdný seznam, takže volající z prázdna nerozliší výpadek a žádné pozastavení. Bez mounted vrací nalezené stopped bez dialogu. Jde o další GET vedle automatické obnovy, nikoli její omezený čítač.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-2c29689d3c63fb74"></a>
### `maybeShowAppkaNecela.@then:1`

**ID:** `SYMBOL-2c29689d3c63fb74` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:600`

```dart
(t)
```

Z načteného katalogu pro značku stavového dialogu vybere globální version, chybějící nahradí nulou.

**Vstupy, výsledek, účinky a meze:** Není to číslo skutečné verze každého pozastaveného účelu ani stavové oprávnění; slouží místní jednorázovosti.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-e2a40308ed3c6275"></a>
### `maybeShowAppkaNecela.@onError:1`

**ID:** `SYMBOL-e2a40308ed3c6275` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:601`

```dart
(_)
```

Chybu načítání katalogu převede na číslo 0 pro značku stavového dialogu.

**Vstupy, výsledek, účinky a meze:** Dovolí zobrazit nalezené pozastavení i bez textů, ale různé nedostupné katalogy pak sdílejí stejný klíč v0.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-a86d2ae0efe34ae2"></a>
### `_currentLocale`

**ID:** `SYMBOL-a86d2ae0efe34ae2` · **Umístění:** `mobile/lib/presentation/pages/consents/reconsent_page.dart:616`

```dart
String _currentLocale()
```

Vrátí jazyk z AppSettingsNotifier, při chybě cs.

**Vstupy, výsledek, účinky a meze:** Samostatný helper automatických cest; neprovádí překlad českých UI řetězců ani serverové jazykové ověření.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.


<a id="symbol-cd0ccdfd5516c236"></a>

### `_ConsentsPageState._odkazNaStranku`

**ID:** `SYMBOL-cd0ccdfd5516c236` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:526–555` · **Současný běh:** NEPROVEDENO.

```dart
Widget _odkazNaStranku(ThemeData theme, _ConsentPurpose p)
```

**Účel:** Zobrazí účel s vlastní spravovací cestou jako odkazovou kartu.

**Postup a rozhodování:** Čte _granted[p.key]??false, vykreslí popis a uděleno/neuděleno a registruje onTap.

**Chyby a meze:** Pouhé otevření /donation neodvolává data_donation_cycle. Metadata cesty nejsou příslib granulárního ovládání cílové stránky.

**Vstupy a předpoklady:** Čistý prototyp: `Widget _odkazNaStranku(ThemeData theme, _ConsentPurpose p)`. Zachycený kontext vlastníka _ConsentsPageState.

**Výstup:** Widget Card s ListTile.

**Vedlejší účinky:** Pouze konstrukce hodnoty či stromu widgetů a registrace obsluh; samotná tato konstrukce nic neuděluje ani neodvolává.

**Volající a návaznosti:** _buildBody pro položky data_donation a data_donation_cycle s nenull cesta.

**Čas a souběh:** Synchronní sestavení odkazové karty pro zachycenou položku a aktuální snapshot. Asynchronní navigace a následný refresh začnou až po pozdějším onTap. Karta nemá vlastní in-flight zámek.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `87bb91239638cb23d5fc4a4b833e7949e28fdf4ff36b74863690b63d7c30b69d`.

<a id="symbol-a43293463ae832f5"></a>

### `_ConsentsPageState._odkazNaStranku.@onTap:1`

**ID:** `SYMBOL-a43293463ae832f5` · **Zdroj:** `mobile/lib/presentation/pages/consents/consents_page.dart:549–552` · **Současný běh:** NEPROVEDENO.

```dart
()
```

**Účel:** Přejde na vlastní stránku účelu a obnoví snapshot po návratu.

**Postup a rozhodování:** Await context.push\<void>(p.cesta!), potom při mounted await _load.

**Chyby a meze:** Nenull cestu zajišťuje _buildBody. Nevolá grant/revoke a při kliknutí nemá vlastní busy zámek proti druhému otevření.

**Vstupy a předpoklady:** Čistý prototyp: `()`. Zachycený kontext vlastníka _ConsentsPageState._odkazNaStranku.

**Výstup:** `Future<void>` po navigaci a případné obnově.

**Vedlejší účinky:** Navigace do p.cesta a nový snapshot po návratu včetně nepřímých lokálních zrcadel.

**Volající a návaznosti:** ListTile consent_link_data_donation a consent_link_data_donation_cycle.

**Čas a souběh:** Po klepnutí čeká na dokončení context.push dané cesty. Po návratu čeká na _load pouze při mounted. Nemá vlastní busy příznak ani slučování opakovaných klepnutí; dvě otevření či refresh mohou být souběžné.

SHA-256 celého zdroje: `a38288eb5e187b0ce2ea1bd719d5298d2302ed023471357e704a7547af721d78`.

SHA-256 přesného segmentu: `790afd212f1f7d58e3dd20a6c4b15a64f0825610c809010a642e165199edaaae`.

