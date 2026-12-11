# Reference Garminu: párovací klient

[Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md)

Základ reference tvoří 54 deklarací dvou primárních souborů: dva moduly, dvě request třídy a 50 metod. Doplněno je pět jednotlivě popsaných URL konstant z generovací šablony widgetu 1.31.0. Jde o fragment téhož modulu GlucoBitePairing, nikoli třetí runtime modul. Původní lexikální inventář a jeho důkazy zůstávají historické; nové adresové vazby byly ručně staticky přečteny. Reference odlišuje kód, čekající token, aktivní přístup, časovou bránu a skutečnou serverovou odpověď. Nejde o nový compiler AST, typecheck, překlad nebo nativní běh.

## Soubor `GlucoBitePairing.mc`

<a id="symbol-5e7d3f259b7dd5c3"></a>
### `GlucoBitePairing`

**ID:** `SYMBOL-5e7d3f259b7dd5c3` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:110–1147`.

```text
module GlucoBitePairing
```

**Účel:** Vlastní párovací stav widgetu a společné názvy serverových endpointů používané popředím, pozadím a náhledem.

**Vstupy:** Metody párování používají lokální stav, čas a odpovědi podle vlastních karet. Úzká současná změna přesouvá definice URL do generované části téhož modulu; původem je GB_API_BASE_URL z build konfigurace, ne runtime argument uživatele nebo soukromý telefonní origin.

**Výsledek:** Sdílené pojmenované konstanty URL_API, URL_CURRENT, URL_INIT, URL_POLL a URL_UNPAIR jsou vytvořené z tracked šablony při buildu. Samotný tento soubor jejich literály už neobsahuje; nejde o odstranění endpointů nebo o druhý nový runtime modul.

**Postup:** Tracked šablona deklaruje (:background) module GlucoBitePairing s pěti plnými literalovými výrazy. Build nahrazuje společnou značku originem a zapíše GlucoBiteServer.mc vedle původního zdroje. Tento runtime modul tak bere doplněné konstanty pod stejným jménem, zatímco PairRequest a UnpairRequest nadále používají své existující cesty a callbacky.

**Vedlejší účinky:** Konstanty samy nedělají síťové IO. Párovací metody nadále vlastní lokální kód, pending token, busy/cooldown a callbacky podle dřívějších karet; tato reference nesjednocuje ani nepřepisuje jejich stavové přechody. Generování souboru provádí build skript, nikoli runtime modul.

**Chyby a meze:** Generovaný GlucoBiteServer.mc vzniká při sestavení; samotný tracked strom se šablonou nelze vydávat za hotový build. Soukromá konfigurace nebyla otevřena. Přítomnost šablony ani anotace není nový důkaz SDK překladu, paměti, sítě či instalace. Změna adresy neruší staré tokeny ani automaticky nepřepne existující instalaci.

**Volající a návaznosti:** Background používá URL_API s příponami /batch a /current; Fetcher a GlanceNet URL_CURRENT. GlucoBitePairRequest volí URL_INIT pro žádost o kód, jinak URL_POLL. GlucoBiteUnpairRequest v PairingFg používá URL_UNPAIR s vlastním Bearer tokenem a bez těla.

**Čas a souběh:** Adresy jsou zakompilované a za běhu se samy nemění. Současný přezkum pokrývá deklaraci, přesun endpointů, šablonu a skutečné callery; staré individuální metody párování si ponechávají původní důkazy a nejsou tím nově vykonané.

**Rozsah ověření:** Statické čtení změny widgetu 1.31.0 a uvedených vazeb dne 29. října 2026. U modulu je úzký rozsah výslovně oddělen od starších jednotlivých metod. Bez nového překladu, spuštění, síťového požadavku či pixelové zkoušky.

**Souvislosti:** [Modulový výklad](../../technika/garmin-parovani-klient.md) · [Widget pro uživatele](../../uzivatel/garmin-widget.md) · [Doložená vydání](../../zmeny/vydani.md) · [Reference](../README.md).

**Další návaznosti:** [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-cb039c8fbe3d10e9"></a>
### `GlucoBitePairing.URL_API`

**ID:** `SYMBOL-cb039c8fbe3d10e9` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteServer.mc.sablona:32`.

```text
const URL_API = "@@GB_API_BASE_URL@@/api/v1/garmin-ciq";
```

**Účel:** Základní API adresa pro background dávku a samostatné current.

**Vstupy:** Při generování vstupuje GB_API_BASE_URL jako serverový origin. Za běhu tato konstanta nepřijímá argument ani nečte konfiguraci telefonu.

**Výsledek:** Tracked šablona obsahuje řetězec @@GB_API_BASE_URL@@/api/v1/garmin-ciq; generátor značku nahradí ověřeným originem. Nejde o předem určenou veřejnou adresu.

**Postup:** Celý endpoint je v šabloně doslovný řetězec ve fragmentu (:background) module GlucoBitePairing. Build provádí textovou náhradu a vytvoří ignorovaný soubor GlucoBiteServer.mc, nikoli nový runtime modul.

**Vedlejší účinky:** Konstanta sama neodesílá požadavek ani nic nezapisuje. Zápis generovaného souboru provádí build skript; skutečné síťové účinky má uvedený caller.

**Chyby a meze:** Samotná značka není provozní endpoint; platná konfigurace a generování jsou předpoklad překladu. Soukromý config ani generovaný obsah zde nebyly otevřeny. Přítomnost konstanty neprokazuje dosažitelnost, oprávnění nebo nasazení endpointu.

**Volající a návaznosti:** GlucoBiteBackground._sendBatch přidává /batch; _fetchCurrent přidává /current.

**Čas a souběh:** Adresa je zakompilovaná do daného widgetu; samotná změna konfigurace bez nového sestavení nepřepne existující instalaci. Nemění platnost či odvolání už uloženého tokenu.

**Kontext:** [Párovací klient](../../technika/garmin-parovani-klient.md) · [Sestavení widgetu](../../instalace/garmin-widget.md) · [Serverový přenos](../../api/operace/garmin_ciq.md). Ručně přečtená šablona a konkrétní callery, bez generování, překladu nebo síťového běhu.


<a id="symbol-3fc5913b972321b6"></a>
### `GlucoBitePairing.URL_CURRENT`

**ID:** `SYMBOL-3fc5913b972321b6` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteServer.mc.sablona:34`.

```text
const URL_CURRENT = "@@GB_API_BASE_URL@@/api/v1/garmin-ciq/current";
```

**Účel:** Celá adresa GET current pro popředí a náhled.

**Vstupy:** Při generování vstupuje GB_API_BASE_URL jako serverový origin. Za běhu tato konstanta nepřijímá argument ani nečte konfiguraci telefonu.

**Výsledek:** Tracked šablona obsahuje řetězec @@GB_API_BASE_URL@@/api/v1/garmin-ciq/current; generátor značku nahradí ověřeným originem. Nejde o předem určenou veřejnou adresu.

**Postup:** Celý endpoint je v šabloně doslovný řetězec ve fragmentu (:background) module GlucoBitePairing. Build provádí textovou náhradu a vytvoří ignorovaný soubor GlucoBiteServer.mc, nikoli nový runtime modul.

**Vedlejší účinky:** Konstanta sama neodesílá požadavek ani nic nezapisuje. Zápis generovaného souboru provádí build skript; skutečné síťové účinky má uvedený caller.

**Chyby a meze:** Samotná značka není provozní endpoint; platná konfigurace a generování jsou předpoklad překladu. Soukromý config ani generovaný obsah zde nebyly otevřeny. Přítomnost konstanty neprokazuje dosažitelnost, oprávnění nebo nasazení endpointu.

**Volající a návaznosti:** GlucoBiteFetcher.refresh a GlucoBiteGlanceNet.send používají GET, null tělo, Bearer a JSON.

**Čas a souběh:** Adresa je zakompilovaná do daného widgetu; samotná změna konfigurace bez nového sestavení nepřepne existující instalaci. Nemění platnost či odvolání už uloženého tokenu.

**Kontext:** [Párovací klient](../../technika/garmin-parovani-klient.md) · [Sestavení widgetu](../../instalace/garmin-widget.md) · [Serverový přenos](../../api/operace/garmin_ciq.md). Ručně přečtená šablona a konkrétní callery, bez generování, překladu nebo síťového běhu.


<a id="symbol-5d891dc7ac14444a"></a>
### `GlucoBitePairing.URL_INIT`

**ID:** `SYMBOL-5d891dc7ac14444a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteServer.mc.sablona:37`.

```text
const URL_INIT = "@@GB_API_BASE_URL@@/api/v1/garmin-ciq/pair-init";
```

**Účel:** Celá adresa žádosti hodinek o párovací kód.

**Vstupy:** Při generování vstupuje GB_API_BASE_URL jako serverový origin. Za běhu tato konstanta nepřijímá argument ani nečte konfiguraci telefonu.

**Výsledek:** Tracked šablona obsahuje řetězec @@GB_API_BASE_URL@@/api/v1/garmin-ciq/pair-init; generátor značku nahradí ověřeným originem. Nejde o předem určenou veřejnou adresu.

**Postup:** Celý endpoint je v šabloně doslovný řetězec ve fragmentu (:background) module GlucoBitePairing. Build provádí textovou náhradu a vytvoří ignorovaný soubor GlucoBiteServer.mc, nikoli nový runtime modul.

**Vedlejší účinky:** Konstanta sama neodesílá požadavek ani nic nezapisuje. Zápis generovaného souboru provádí build skript; skutečné síťové účinky má uvedený caller.

**Chyby a meze:** Samotná značka není provozní endpoint; platná konfigurace a generování jsou předpoklad překladu. Soukromý config ani generovaný obsah zde nebyly otevřeny. Přítomnost konstanty neprokazuje dosažitelnost, oprávnění nebo nasazení endpointu.

**Volající a návaznosti:** GlucoBitePairRequest.send ji volí pro REQ_INIT; POST JSON device_id/device_model bez Bearer.

**Čas a souběh:** Adresa je zakompilovaná do daného widgetu; samotná změna konfigurace bez nového sestavení nepřepne existující instalaci. Nemění platnost či odvolání už uloženého tokenu.

**Kontext:** [Párovací klient](../../technika/garmin-parovani-klient.md) · [Sestavení widgetu](../../instalace/garmin-widget.md) · [Serverový přenos](../../api/operace/garmin_ciq.md). Ručně přečtená šablona a konkrétní callery, bez generování, překladu nebo síťového běhu.


<a id="symbol-fdc9a4221e36612c"></a>
### `GlucoBitePairing.URL_POLL`

**ID:** `SYMBOL-fdc9a4221e36612c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteServer.mc.sablona:40`.

```text
const URL_POLL = "@@GB_API_BASE_URL@@/api/v1/garmin-ciq/pair-poll";
```

**Účel:** Celá adresa vyzvedávání výsledku párování.

**Vstupy:** Při generování vstupuje GB_API_BASE_URL jako serverový origin. Za běhu tato konstanta nepřijímá argument ani nečte konfiguraci telefonu.

**Výsledek:** Tracked šablona obsahuje řetězec @@GB_API_BASE_URL@@/api/v1/garmin-ciq/pair-poll; generátor značku nahradí ověřeným originem. Nejde o předem určenou veřejnou adresu.

**Postup:** Celý endpoint je v šabloně doslovný řetězec ve fragmentu (:background) module GlucoBitePairing. Build provádí textovou náhradu a vytvoří ignorovaný soubor GlucoBiteServer.mc, nikoli nový runtime modul.

**Vedlejší účinky:** Konstanta sama neodesílá požadavek ani nic nezapisuje. Zápis generovaného souboru provádí build skript; skutečné síťové účinky má uvedený caller.

**Chyby a meze:** Samotná značka není provozní endpoint; platná konfigurace a generování jsou předpoklad překladu. Soukromý config ani generovaný obsah zde nebyly otevřeny. Přítomnost konstanty neprokazuje dosažitelnost, oprávnění nebo nasazení endpointu.

**Volající a návaznosti:** GlucoBitePairRequest.send ji používá pro poll; POST JSON device_id/code bez Bearer.

**Čas a souběh:** Adresa je zakompilovaná do daného widgetu; samotná změna konfigurace bez nového sestavení nepřepne existující instalaci. Nemění platnost či odvolání už uloženého tokenu.

**Kontext:** [Párovací klient](../../technika/garmin-parovani-klient.md) · [Sestavení widgetu](../../instalace/garmin-widget.md) · [Serverový přenos](../../api/operace/garmin_ciq.md). Ručně přečtená šablona a konkrétní callery, bez generování, překladu nebo síťového běhu.


<a id="symbol-ec21712ee763e8e1"></a>
### `GlucoBitePairing.URL_UNPAIR`

**ID:** `SYMBOL-ec21712ee763e8e1` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBiteServer.mc.sablona:44`.

```text
const URL_UNPAIR = "@@GB_API_BASE_URL@@/api/v1/garmin-ciq/unpair";
```

**Účel:** Celá adresa odvolání vlastního device tokenu hodinek.

**Vstupy:** Při generování vstupuje GB_API_BASE_URL jako serverový origin. Za běhu tato konstanta nepřijímá argument ani nečte konfiguraci telefonu.

**Výsledek:** Tracked šablona obsahuje řetězec @@GB_API_BASE_URL@@/api/v1/garmin-ciq/unpair; generátor značku nahradí ověřeným originem. Nejde o předem určenou veřejnou adresu.

**Postup:** Celý endpoint je v šabloně doslovný řetězec ve fragmentu (:background) module GlucoBitePairing. Build provádí textovou náhradu a vytvoří ignorovaný soubor GlucoBiteServer.mc, nikoli nový runtime modul.

**Vedlejší účinky:** Konstanta sama neodesílá požadavek ani nic nezapisuje. Zápis generovaného souboru provádí build skript; skutečné síťové účinky má uvedený caller.

**Chyby a meze:** Samotná značka není provozní endpoint; platná konfigurace a generování jsou předpoklad překladu. Soukromý config ani generovaný obsah zde nebyly otevřeny. Přítomnost konstanty neprokazuje dosažitelnost, oprávnění nebo nasazení endpointu.

**Volající a návaznosti:** GlucoBiteUnpairRequest.send v PairingFg používá POST bez těla s Bearer rušeného tokenu.

**Čas a souběh:** Adresa je zakompilovaná do daného widgetu; samotná změna konfigurace bez nového sestavení nepřepne existující instalaci. Nemění platnost či odvolání už uloženého tokenu.

**Kontext:** [Párovací klient](../../technika/garmin-parovani-klient.md) · [Sestavení widgetu](../../instalace/garmin-widget.md) · [Serverový přenos](../../api/operace/garmin_ciq.md). Ručně přečtená šablona a konkrétní callery, bez generování, překladu nebo síťového běhu.

<a id="symbol-ea5916dfded2bec2"></a>
### `GlucoBitePairing.enableForeground`

**ID:** `SYMBOL-ea5916dfded2bec2` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:311`

```text
function enableForeground() as Void
```

Povolí foreground pokusy v rámci nynějšího běhu modulu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů nastaví _fgAllowed=true. Volá hlavní view při onShow; metoda sama nic neposílá a nepotvrzuje účet. Zde není protilehlé resetování flagu při onHide, které zastavuje ticker jinde. Guard má odlišit dosažení plné view, ne ověřovat token nebo uživatelskou relaci.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-2979f9564f8a3e8e"></a>
### `GlucoBitePairing.hasToken`

**ID:** `SYMBOL-2979f9564f8a3e8e` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:319`

```text
function hasToken() as Lang.Boolean
```

Zjistí přítomnost neprázdného řetězce aktivního tokenu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Čte jwt_token v catch; chyba, null, jiný typ nebo prázdný String dávají false. True není ověření podpisu, platnosti, odvolání či vlastního účtu. Volají párovací predikáty a foreground ticker; Storage se nemění.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-d98dde2a2f3534ed"></a>
### `GlucoBitePairing.needsPairing`

**ID:** `SYMBOL-d98dde2a2f3534ed` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:327`

```text
function needsPairing() as Lang.Boolean
```

Zjistí existenci značky potřeby nového spárování.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Čte needs_pairing, při chybě false, jinak v!=null. Není to přesné bool true: i jiná nenull hodnota znamená přítomný marker. Sama token nemaže, nevyhodnocuje jeho podpis a neprovádí síť. Příznak používají běžné datové brány a opravné párování.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-904f05c78d8fc751"></a>
### `GlucoBitePairing.awaitingRepair`

**ID:** `SYMBOL-904f05c78d8fc751` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:354`

```text
function awaitingRepair() as Lang.Boolean
```

Předá běžnému datovému klientovi stav potřeby nového párování.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů vrátí needsPairing. Je to pojmenovaný obal stejného lokálního markeru, nikoli další zámek nebo serverový dotaz. Ruční current obnova jej neobchází; vlastní párovací požadavky používají odlišnou cestu.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-7438c5de475de638"></a>
### `GlucoBitePairing.shouldRecheckToken`

**ID:** `SYMBOL-7438c5de475de638` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:381`

```text
function shouldRecheckToken(now as Lang.Number) as Lang.Boolean
```

Rozhodne, zda už smí nastat další kontrola dříve odmítnutého tokenu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vstup now je Number epochové sekundy. Bez needsPairing false. Chybějící Number pair_rej_at zkusí založit na now a vrátí false; nejde o okamžitý kontrolní request. Now před stopou také false. Jinak now-at>=21600s, včetně hranice, dává true. Čtení/zápis mají fallbacky helperů, samotná funkce síť neprovádí. Jde o projektovou kadenci opravné kontroly, nikoli obecnou expiraci JWT.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-29b51dd2ea5a9465"></a>
### `GlucoBitePairing.noteTokenRecheck`

**ID:** `SYMBOL-29b51dd2ea5a9465` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:397`

```text
function noteTokenRecheck(now as Lang.Number) as Void
```

Zaznamená čas kontrolního pokusu odmítnutého tokenu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Uloží předané epochové sekundy Number do pair_rej_at v try/catch a nic nevrací. Neoznačuje úspěšnou autorizaci nebo dokončené nové párování; chyba zápisu se nepředává jako výsledek. Používá navazující background opravná cesta.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-803fce1b75549a00"></a>
### `GlucoBitePairing.liveCode`

**ID:** `SYMBOL-803fce1b75549a00` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:427`

```text
function liveCode(now as Lang.Number) as Lang.String or Null
```

Vrátí uložený kód jen před místní časovou hranicí platnosti.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vstup now epochové sekundy porovná s Number expirací přes exp>now. Rovnost už neprojde. Potom vrací neprázdný String kódu přes _str, bez formátové validace či nového serverového ověření. Chybějící/nečíselný čas dá null. Neodstraňuje starý kód; to dělají jiné větve.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-e64d5b4eaa056c22"></a>
### `GlucoBitePairing.dropCode`

**ID:** `SYMBOL-e64d5b4eaa056c22` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:439`

```text
function dropCode() as Void
```

Pokusí se odstranit kód i jeho expiraci z místní storage.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů sekvenčně smaže dva klíče v jednom try/catch. První vyhození může druhé mazání přeskočit, žádné zpětné čtení nebo Boolean doručenku nevrací. Neposílá odvolání kódu na server a nemaže aktivní token.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-f35e6c3fed26b094"></a>
### `GlucoBitePairing.pendingToken`

**ID:** `SYMBOL-f35e6c3fed26b094` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:454`

```text
function pendingToken() as Lang.String or Null
```

Vrátí dosud lokálně použitelný token čekající na potvrzení člověkem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vyžaduje Number K_PEND_AT a odstup Time.now-at<86400s; přesná 24 h hranice dává null. Potom vrací neprázdný String K_PEND. Budoucí časová stopa nemá vlastní odmítnutí, záporný odstup proto může větev prodloužit. Neověřuje JWT nebo serverovou platnost a neaktivuje token. Bez timestampu je i uložený token nepoužitelný. Přímo Time.now může vyhodit mimo čtecí helper.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-ee951a13f5b2f08a"></a>
### `GlucoBitePairing.hasPendingToken`

**ID:** `SYMBOL-ee951a13f5b2f08a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:469`

```text
function hasPendingToken() as Lang.Boolean
```

Převede dostupnost čekajícího tokenu na boolean.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vrací pendingToken()!=null se stejnou 24 h a typovou podmínkou. Neznamená přihlášený účet; isPairing tento stav zahrnuje, zatímco shouldPair v něm nové requesty blokuje. Nemá vlastní catch ani aktivaci.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-d5e09e9ba5e5bc84"></a>
### `GlucoBitePairing.dropPending`

**ID:** `SYMBOL-d5e09e9ba5e5bc84` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:477`

```text
function dropPending() as Void
```

Pokusí se zahodit čekající token, hint a čas jeho přijetí.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Tři mazání jsou v jednom catch, bez transakce a potvrzeného readbacku. Nemaže jwt_token a nevolá serverové unpair; odmítnutý nový přístup proto nelze zaměnit s odvoláním již aktivního. Volají potvrzení/odmítnutí a úklid neplatné čekající stopy.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-f64de5a6531e7f8d"></a>
### `GlucoBitePairing.isPairing`

**ID:** `SYMBOL-f64de5a6531e7f8d` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:495`

```text
function isPairing() as Lang.Boolean
```

Složí lokální informaci, zda je párovací průchod ještě rozpracovaný.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Postupně true pro pending token, busy, needsPairing nebo platný liveCode(now). Nevyžaduje, že právě běží HTTP; čekání na potvrzení je také true. Při nepoužitelném stavu false. Samo nic nezapisuje a neověřuje spojení nebo dokončený účet.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-f707825d1bd14152"></a>
### `GlucoBitePairing.isBusy`

**ID:** `SYMBOL-f707825d1bd14152` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:514`

```text
function isBusy() as Lang.Boolean
```

Vyhodnotí časovou platnost značky párovacího requestu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Chybějící Number pair_busy vrací false, jinak Time.now-busy < 120 s. Přesná hranice 120 s busy uvolní logicky, přestože skutečný callback může přijít později; budoucí stopa záporným rozdílem blokuje. Nečte Communications a marker zde nemaže. Nejde o formální zámek nebo request-ID korelaci.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-e226876b34b8bacf"></a>
### `GlucoBitePairing.shouldPair`

**ID:** `SYMBOL-e226876b34b8bacf` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:524`

```text
function shouldPair() as Lang.Boolean
```

Určí, zda lokální stav dovoluje další získávání přístupu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pending token vrátí false, protože čeká na člověka. Bez aktivního tokenového řetězce true, jinak podle needsPairing. Nekontroluje busy/cooldown/foreground a nic neposílá; tyto další brány vlastní tryPair. Neplatnost uloženého JWT sám nepočítá.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-4bba1c850c6fa951"></a>
### `GlucoBitePairing.tryPair`

**ID:** `SYMBOL-4bba1c850c6fa951` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:564`

```text
function tryPair(fromBackground as Lang.Boolean) as Lang.Boolean
```

Podle stavu a kontextu zkusí poll existujícího kódu nebo nové init v popředí.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bool fromBackground obejde jen foreground povolení. Před dalšími branami zkusí zahodit neplatnou čekající stopu, pokud v ní ještě je tokenový String. ShouldPair, busy < 120 s a now<cool jsou samostatné návraty false. S liveCode zavolá _send REQ_POLL. Bez platného kódu zkusí starý zahodit; background vrací false a nový init nezaloží. Foreground zavolá REQ_INIT s textem získávání kódu. Boolean značí výsledek předání send, ne připojení účtu. Neobsahuje globální catch nebo atomické převzetí busy a nezachytává generaci požadavku.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-72bdb67bb58ec063"></a>
### `GlucoBitePairing._send`

**ID:** `SYMBOL-72bdb67bb58ec063` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:641`

```text
function _send(kind as Lang.Number, code as Lang.String,
                   fromBackground as Lang.Boolean, now as Lang.Number,
                   msg as Lang.String) as Lang.Boolean
```

Připraví globální stopu requestu a uchová jeho objekt po dobu asynchronní odpovědi.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá kind, code, fromBackground, now epochové sekundy a text. Zapíše busy/kind, volitelně zprávu, vytvoří GlucoBitePairRequest, uloží _req a vrátí req.send(). Úložné zápisy a konstrukce před send nemají vlastní catch. _req je jediná reference, nikoli seznam korelovaných requestů; tento helper neověřuje generaci nebo předchozí odpověď.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-781086581800deed"></a>
### `GlucoBitePairing._noteUnpair`

**ID:** `SYMBOL-781086581800deed` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:661`

```text
function _noteUnpair(rc as Lang.Number, now as Lang.Number) as Void
```

Uloží diagnostický stav pokusu serverového odvolání.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Number rc a epochové sekundy now ukládá do pair_unp_rc/at v jednom catch. Hodnoty 1/2/3 jsou místní SENDING/SKIPPED/THROWN, později může stejné pole nést raw HTTP kód. Neznamenají všechny HTTP odpověď a není to potvrzení zneplatnění tokenu. První chyba může další zápis přeskočit.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-77be0320869bf0db"></a>
### `GlucoBitePairing._onUnpair`

**ID:** `SYMBOL-77be0320869bf0db` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:679`

```text
function _onUnpair(responseCode as Lang.Number, now as Lang.Number) as Void
```

Předá raw výsledek serverového odvolání pouze diagnostické stopě.

**Vstupy, výsledek, účinky, chyby a návaznosti:** ResponseCode a now předá _noteUnpair. Tělo odpovědi ani revoked boolean zde nevyhodnocuje, nevrací uložený token a nevynucuje nové párovací cooldown okno. Místní odpárování je řízené volajícím Diag, ne touto odezvou.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-e89aed1042f65725"></a>
### `GlucoBitePairing.abort`

**ID:** `SYMBOL-e89aed1042f65725` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:695`

```text
function abort() as Void
```

Uklidí synchronně selhaný request a rozliší odvolání od běžného párování.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Z now a uloženého busy druhu zjistí REQ_UNPAIR. Zkusí smazat busy/kind; pro unpair uložit RC_THROWN, jinak cooldown now+120s. Běžné párování navíc dostane zprávu o spojení; unpair tuto zprávu/cooldown nevytváří. Nakonec _req=null. Část mazání je v catch, Time.now/čtení a vybrané následné kroky mají vlastní meze. Nevrací potvrzení rollbacku storage a neumí zrušit už odeslaný HTTP request.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-ee0e5e8ccdd750f0"></a>
### `GlucoBitePairing.handleResponse`

**ID:** `SYMBOL-ee0e5e8ccdd750f0` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:722`

```text
function handleResponse(kind as Lang.Number, responseCode as Lang.Number,
                            data) as Void
```

Vyčistí globální busy stopu a rozdělí odpověď podle druhu requestu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá kind, responseCode a data. Nejprve načte now a bez lokálního catch smaže busy/kind a _req=null; pak dispatch INIT→_onInit, POLL→_onPoll, UNPAIR→_onUnpair, neznámý druh bez dalšího handleru. Neporovnává zachycenou generaci ani identitu právě uloženého requestu. Toto není stejná ochrana jako Current.store pro zdravotní odpověď. Nadřazené request callbacky chybu zachytávají, ale předchozí dílčí účinky nevracejí.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-8da90d33625a1774"></a>
### `GlucoBitePairing._onInit`

**ID:** `SYMBOL-8da90d33625a1774` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:748`

```text
function _onInit(responseCode as Lang.Number, data, now as Lang.Number) as Void
```

Převede init odpověď na uložený kód nebo chybový cooldown.

**Vstupy, výsledek, účinky, chyby a návaznosti:** 200 s Dictionary vyžaduje neprázdný String code. Uloží kód a now+_ttl(data), odstraní zprávu/čas a nastaví cooldown now+10s. Formát kódu zde znovu nevaliduje. Chybějící kód ve 200 mapě vede na fail 120 s, 429 na fail 600 s, ostatní kódy na _netText a 120 s. Nezakládá čekající/aktivní token. Zápisy nejsou transakční, chyby může zachytit vyšší callback po částečném uložení.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-b312cf7bcabdca67"></a>
### `GlucoBitePairing._onPoll`

**ID:** `SYMBOL-b312cf7bcabdca67` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:780`

```text
function _onPoll(responseCode as Lang.Number, data, now as Lang.Number) as Void
```

Rozliší připravený token, čekání na mobil a odmítnutý nebo omezený poll.

**Vstupy, výsledek, účinky, chyby a návaznosti:** 200+Dictionary vyžaduje neprázdný String device_token a předá jej _stashToken; bez něj fail 120 s. 202 nastaví další poll nejdříve now+10s. 400 zahodí kód a nastaví zprávu/cooldown 30 s. 429 použije 300 s, ostatní _netText/120s. Přijatý token se zde pouze odloží k potvrzení, neaktivuje. Další poll stejného jednorázově spotřebovaného serverového kódu nemusí obnovit ztracenou 200 odpověď; serverový kontrakt je samostatný.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-18b8deec0a8eeab6"></a>
### `GlucoBitePairing._ttl`

**ID:** `SYMBOL-18b8deec0a8eeab6` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:827`

```text
function _ttl(d as Lang.Dictionary) as Lang.Number
```

Normalizuje serverem dodané trvání platnosti kódu pro místní odpočet.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Z Dictionary čte expires_in_seconds. Number použije přímo, Float převede toNumber, jiný/chybějící typ vede k default 300 s. Výsledek omezí na 30..3600 s včetně hranic. Nečte absolutní expiraci, síťovou latenci ani hodiny serveru. Samotný návrat nic neukládá; _onInit přičítá trvání k místnímu času přijetí.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-b61cfbf3da2396bd"></a>
### `GlucoBitePairing._stashToken`

**ID:** `SYMBOL-b61cfbf3da2396bd` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:853`

```text
function _stashToken(token as Lang.String, d as Lang.Dictionary,
                         now as Lang.Number) as Void
```

Uloží vyzvednutý přístup jako čekající na potvrzení účtu v hodinkách.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá token, Dictionary odpovědi a now epochové sekundy. Nejdříve K_PEND, potom neprázdný user_hint nebo jeho smazání a K_PEND_AT. Zkusí zahodit kód a odstranit cooldown, nastaví vysvětlení čekání. Nezapisuje jwt_token a nespouští upload pod novým tokenem. Není transakce: chyba může ponechat kombinaci částečných pending údajů. Hint je nápověda z odpovědi, ne lokální ověření identity nebo podpisu.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-b5dd1803675e21b8"></a>
### `GlucoBitePairing._fail`

**ID:** `SYMBOL-b5dd1803675e21b8` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:893`

```text
function _fail(msg as Lang.String, now as Lang.Number,
                   coolSeconds as Lang.Number) as Void
```

Nastaví další povolený čas pokusu a uživatelskou zprávu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pro text msg, epochové sekundy now a interval coolSeconds uloží K_COOL=now+interval, pak _setMsg. Neřeší sám validaci velikosti intervalu, kind, kód nebo aktivní token. První zápis nemá vlastní catch a může přeskočit zprávu; funkce nic nevrací. Konkrétní interval vybírá init/poll chybová větev.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-5a4b493af19eafd8"></a>
### `GlucoBitePairing._netText`

**ID:** `SYMBOL-5a4b493af19eafd8` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:901`

```text
function _netText(code as Lang.Number) as Lang.String
```

Převede chybný výsledek párování na stručnou zprávu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Number kód -104/-300/404 má specifický text telefonu/internetu/adresy serveru nebo chybějící funkce. Od commitu `7aac9fcff` (17. 11. 2026, widget 1.31.0) vrací 404 text „Zkontroluj adresu serveru, nebo server neumi parovani.“, protože 404 vrací i chybná adresa serveru; widget 1.30.1 (na hodinkách majitele do 18. 11. 2026) měl dřívější „Server zatim neumi parovani z hodinek.“. Větve se nezměnily. >=500 serverový problém, jiný záporný obecné spojení, ostatní obecné neúspěšné párování.429 řeší dřívější konkrétní handler. Neprovádí diagnostický test příčiny, síť ani zápis; vrací String pro _fail.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-7640226e8bebce52"></a>
### `GlucoBitePairing.deviceId`

**ID:** `SYMBOL-7640226e8bebce52` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:972`

```text
function deviceId() as Lang.String
```

Vrátí uložené identifikační označení instalace, nebo jej zkusí vytvořit.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Neprázdný uložený String device_id vrací bez další validace. Jinak _newDeviceId a best-effort zápis, poté vygenerované ID. Chyba storage nevytváří trvalost: další volání může generovat znovu a nemusí mít stejné ID. Není to přístupové tajemství ani ověření identity člověka; server pro init/poll používá ID spolu s kódem.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-0e9ec57239da943a"></a>
### `GlucoBitePairing._newDeviceId`

**ID:** `SYMBOL-0e9ec57239da943a` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:985`

```text
function _newDeviceId() as Lang.String
```

Sestaví text identifikátoru z pěti pevných base36 bloků.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Po _seedRandom začne prefixem ciq- a pětkrát vezme (_rand31 XOR _entropy) maskované 31 bity a _base36 s délkou 6. Výsledkem je 34 znaků v běžné větvi. Je to projektový generátor s dostupnými PRNG/časovými podklady, nikoli doložený kryptograficky bezpečný zdroj nebo záruka jedinečnosti. Sám ID neukládá.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-c8e5543cea65dd01"></a>
### `GlucoBitePairing._seedRandom`

**ID:** `SYMBOL-c8e5543cea65dd01` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1011`

```text
function _seedRandom() as Void
```

Pokusí se nastavit PRNG počáteční stav z dostupného směšovaného podkladu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Volá Math.srand(_entropy()) v catch a nic nevrací. Při chybě nepředá stav úspěchu a další generování pokračuje dostupným PRNG. Neověřuje kvalitu náhody, nezískává serverový tajný klíč a nesmí být popisován jako bezpečný generátor tokenů.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-091d3f0952ce45fa"></a>
### `GlucoBitePairing._entropy`

**ID:** `SYMBOL-091d3f0952ce45fa` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1025`

```text
function _entropy() as Lang.Number
```

Smíchá dostupné systémové hodnoty do nezáporného 31bitového čísla.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Začne 0 a v oddělených catch čte epochové sekundy, System.getTimer a freeMemory/usedMemory. Používá XOR a bitové posuny, nakonec AND 0x7FFFFFFF. Chyba jednotlivého zdroje ponechá ostatní nebo nulu. Návrat není změřený počet entropických bitů; nic se neposílá ani neukládá a nejsou zde pacientská data.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-bbd9cf4e7b890736"></a>
### `GlucoBitePairing._rand31`

**ID:** `SYMBOL-bbd9cf4e7b890736` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1043`

```text
function _rand31() as Lang.Number
```

Omezí výsledek dostupného Math.rand na 31bitový rozsah.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů vezme Math.rand, při výjimce vrátí 0, jinak AND 0x7FFFFFFF. Nejde o kontrolu jedinečnosti nebo kryptografické síly. Používá se jen jako podklad identifikátoru v _newDeviceId.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-1f67f658d286598f"></a>
### `GlucoBitePairing._base36`

**ID:** `SYMBOL-1f67f658d286598f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1057`

```text
function _base36(value as Lang.Number, len as Lang.Number) as Lang.String
```

Vypíše z čísla pevný počet číslic abecedy 0–9a–z od nejméně významné pozice.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Value i len jsou Number; value nejprve maskuje 31 bity. V každém kroku přidá znak pro n%36 a n celočíselně dělí 36. Výsledek neobrací, nejde tedy o běžný lidský zápis čísla s nejvyšší pozicí vlevo. Používaná délka 6 je pevná v generátoru, helper sám len nevaliduje. Nic neukládá a není to dekódování tokenu.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-67685f2c61ac7d1c"></a>
### `GlucoBitePairing.deviceModel`

**ID:** `SYMBOL-67685f2c61ac7d1c` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1081`

```text
function deviceModel() as Lang.String
```

Zkusí získat technické označení modelu pro init požadavek.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Čte System.getDeviceSettings().partNumber v catch a vrací neprázdný String, jinak unknown. Neprovádí mapování na lidský obchodní název ani ověření podporovaného modelu. Tento text se posílá serveru jako device_model; není důkazem, že člověk model na telefonu správně potvrdil.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-4e039da520fec92f"></a>
### `GlucoBitePairing.setDoneCallback`

**ID:** `SYMBOL-4e039da520fec92f` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1096`

```text
function setDoneCallback(cb) as Void
```

Nahradí modulový callback pro dokončení foreground odpovědi.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dostává cb bez typové validace a uloží _done. Nemá registraci timeru, síť ani okamžité invoke. Běžný volající je App.onStart s method(:onPairingDone); nová hodnota nahrazuje předchozí referenci.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-4ba77bd036c5f3e9"></a>
### `GlucoBitePairing.notifyDone`

**ID:** `SYMBOL-4ba77bd036c5f3e9` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1100`

```text
function notifyDone() as Void
```

Pokusí se vyvolat uložený dokončovací callback.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Null callback ignoruje, jinak cb.invoke v catch. Nevrací výsledek párování a chybu UI části nepřenese na request callback. Pro background PairRequest vlastní odpovědní cesta místo toho volá Background.exit. Unpair foreground request volá notifyDone také.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-0a096039c11bce10"></a>
### `GlucoBitePairing._setMsg`

**ID:** `SYMBOL-0a096039c11bce10` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1121`

```text
function _setMsg(msg as Lang.String, now as Lang.Number) as Void
```

Omezí opakované zapisování stejné párovací zprávy do storage.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pro msg a now čte starý neprázdný text a Number čas. Pokud jsou texty stejné a now-oldAt<1800s, vrátí bez zápisu; rovnost 1800 už zapisuje. Budoucí starý čas také vede na tuto kratší/zápornou větev. Jinak zapíše text i čas v jednom catch. Jde o četnost zápisu, ne samo o pravidlo viditelnosti zprávy; to vlastní čtenář stavu. Žádný úspěšný návrat zápisu nepotvrzuje.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-5288cbb25af30ecf"></a>
### `GlucoBitePairing._num`

**ID:** `SYMBOL-5288cbb25af30ecf` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1134`

```text
function _num(key as Lang.String) as Lang.Number or Null
```

Přečte pouze Number hodnotu daného klíče.

**Vstupy, výsledek, účinky, chyby a návaznosti:** String key předá Storage.getValue v catch; chyba nebo jiný typ včetně Float vede na null. Nepřevádí text nebo jiné časové typy, nic nezapisuje. Používají časové, stavové a generované helpery; null může znamenat chybu stejně jako nepřítomnost.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-7d75d8306ab804b3"></a>
### `GlucoBitePairing._str`

**ID:** `SYMBOL-7d75d8306ab804b3` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1141`

```text
function _str(key as Lang.String) as Lang.String or Null
```

Přečte neprázdný řetězec daného klíče.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Storage chybu zachytí na null, vrátí jen Lang.String s hodnotou nerovnou prázdnému řetězci. Neprovádí trim, formátovou validaci nebo ověření tokenu. Zprávy, kódy a ID proto mají stejnou základní čtecí podmínku, ne stejnou bezpečnostní roli.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-8254d106b44a8930"></a>
### `GlucoBitePairRequest`

**ID:** `SYMBOL-8254d106b44a8930` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1161`

```text
class GlucoBitePairRequest
```

Uchová parametry jednoho init/poll HTTP požadavku včetně jeho kontextu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Background anotovaná třída nese kind, code a fromBackground, nikoli zachycenou generaci nebo request-ID. Modul drží objekt v _req kvůli asynchronnímu callbacku. Rozdíl kontextu určuje po odpovědi Background.exit proti notifyDone; ne kryptografickou roli účtu.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-be58b941d5e743ff"></a>
### `GlucoBitePairRequest.initialize`

**ID:** `SYMBOL-be58b941d5e743ff` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1167`

```text
function initialize(kind as Lang.Number, code as Lang.String,
                        fromBackground as Lang.Boolean)
```

Uloží druh, kód a background příznak připravovaného requestu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Tři povinné argumenty jen přiřadí do polí bez validace a vedlejšího síťového účinku. Kind má odpovídat INIT/POLL od volajícího; constructor sám nezaloží busy ani nepřidá device_id.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-27ed3d421bd536d3"></a>
### `GlucoBitePairRequest.send`

**ID:** `SYMBOL-27ed3d421bd536d3` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1176`

```text
function send() as Lang.Boolean
```

Pokusí se o POST init nebo poll s identitou instalace a JSON tělem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejprve mimo request try vytvoří body device_id. INIT přidá device_model a volí URL_INIT, ostatní kind použije URL_POLL a code. MakeWebRequest má POST/Content-TypeJSON/JSONresponse a onResponse; nemá Bearer header. Bezvýjimečné API vrací true, synchronní výjimka volá abort a false. Příprava ID/modelu a případná chyba abort nejsou zaručeně pohlcené stejným try. True není odpověď serveru, dokončené párování nebo skutečně doručený request.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-3811be21587d08d3"></a>
### `GlucoBitePairRequest.onResponse`

**ID:** `SYMBOL-3811be21587d08d3` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairing.mc:1227`

```text
function onResponse(responseCode as Lang.Number,
            data as Lang.Dictionary or Lang.String or Null) as Void
```

Předá výsledek párovacího HTTP a ukončí správný background nebo foreground průchod.

**Vstupy, výsledek, účinky, chyby a návaznosti:** ResponseCode Number a Dictionary/String/null data předá handleResponse v catch. Potom při fromBackground zkusí Background.exit(null) v catch, jinak notifyDone. Neprovádí lokální generational/request identity guard; starý callback může měnit globální párovací stav podle stejného handleru. Toto je vymezení zdroje, ne zde pozorovaný skutečný souběh. Neukládá automaticky aktivní token.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

## Soubor `GlucoBitePairingFg.mc`

<a id="symbol-25b415dc630143db"></a>
### `GlucoBitePairingFg`

**ID:** `SYMBOL-25b415dc630143db` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairingFg.mc:45`

```text
module GlucoBitePairingFg
```

Vlastní foreground potvrzení přístupu, jeho aktivaci a best-effort serverové odvolání.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Modul odděluje UI potřebné zápisy a InfoFg úklid od background párovacího jádra. ConfirmPending přejde z čekajícího do aktivního tokenu, rejectPending zahodí čekání, revokeToken pracuje s předaným starým tokenem. Tyto operace nejsou jedna transakce a žádná návratová hodnota není doručenkou všech úložných i síťových účinků.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-40faf078d4b4bba7"></a>
### `GlucoBitePairingFg.bumpGeneration`

**ID:** `SYMBOL-40faf078d4b4bba7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairingFg.mc:52`

```text
function bumpGeneration() as Void
```

Pokusí se posunout místní generaci párování pro následné datové odpovědi.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Čte pair_gen v catch, Number zvýší o 1, jiný typ použije 0 a uloží 1. Chybu nepředává jako false a neprovádí readback. Nejde o podpisový klíč nebo ID HTTP requestu. Při neúspěchu nelze slibovat, že všechny staré datové odpovědi budou tímto krokem odlišeny.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-8f6bd9ca3a4c79de"></a>
### `GlucoBitePairingFg.confirmPending`

**ID:** `SYMBOL-8f6bd9ca3a4c79de` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairingFg.mc:66`

```text
function confirmPending() as Lang.Boolean
```

Zkontroluje místní dostupnost čekajícího tokenu a předá jej aktivaci.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů vezme pendingToken. Není-li String, zkusí dropPending a vrátí false. Jinak čte hint, now, zavolá _activate, zahodí pending a vrátí true. Neověřuje podpis, serverové odvolání nebo skutečný účet mimo dřívější tok. Výjimka _activate může zabránit dropPending i true; vnitřní best-effort resety mohou selhat i při true. Hlavní view tento boolean nepoužije jako důkaz úspěchu, proto návrat na první stránku nestačí.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-6f423ade059c63f4"></a>
### `GlucoBitePairingFg.rejectPending`

**ID:** `SYMBOL-6f423ade059c63f4` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairingFg.mc:98`

```text
function rejectPending() as Void
```

Zahodí čekající potvrzení a připraví získání nového kódu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Načte now, zavolá dropPending/dropCode, zkusí odstranit cooldown a nastaví zprávu o zamítnutí. Nemění jwt_token a nevolá unpair pro pending nebo dřívější aktivní token. Nejde o trvalé odvolání veškerého serverového přístupu; samotné mazání je best effort. Zpráva neprokazuje, že nový init už odešel.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-07e45794d9c14eca"></a>
### `GlucoBitePairingFg.revokeToken`

**ID:** `SYMBOL-07e45794d9c14eca` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairingFg.mc:131`

```text
function revokeToken(token as Lang.String) as Lang.Boolean
```

Zkusí odeslat serverové odvolání konkrétního předaného tokenu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Prázdný token vrátí false. Při párovacím busy nebo čerstvém datovém send busy zaznamená RC_SKIPPED a false, bez čekání či opakování. Jinak uloží busy/kind UNPAIR, stopu SENDING, vytvoří request se stejným tokenem, uchová _req a vrátí send. Zápisy před requestem nemají globální catch. Nezískává token z již smazané storage a sama neprovádí celý lokální úklid; Diag ji volá s dříve zachyceným tokenem. Boolean je předání requestu, nikoli odpověď revoked.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-3a075cb59e6d6d0e"></a>
### `GlucoBitePairingFg._sendBusy`

**ID:** `SYMBOL-3a075cb59e6d6d0e` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairingFg.mc:160`

```text
function _sendBusy(now as Lang.Number) as Lang.Boolean
```

Zkontroluje čerstvý příznak probíhajícího datového odesílání.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vstup now epochové sekundy. Storageget is_sending má catch na false, požaduje přesné true a Number last_send_attempt. Potom now-at < 120 s, včetně záporného rozdílu, znamená busy. Bez čitelné časové stopy false. Není dotaz na skutečné spojení ani zámek doručení; používá se pro opatrné vynechání unpair požadavku.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-9c3d7d6c912be665"></a>
### `GlucoBitePairingFg._activate`

**ID:** `SYMBOL-9c3d7d6c912be665` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairingFg.mc:183`

```text
function _activate(token as Lang.String, hint as Lang.String or Null,
                       now as Lang.Number) as Void
```

Převede potvrzený token do aktivního stavu a pokusí se oddělit cache předchozího párování.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá token String, nullable hint a now epochové sekundy. Nejdřív best-effort bumpGeneration, potom aktivní jwt_token a sekvenční odstranění repair/recheck/error/send/cool stop. Teprve poté čtyři samostatně chráněné InfoFg resety current/fronty/kurzorů/aktivit. Následuje hint nebo smazání, pair_at, dropCode a smazání zprávy/času. Pořadí není atomické: aktivní token může být uložený před neúspěšným úklidem, chyba v nechráněném zápisu může přeskočit pozdější kroky. Žádný readback všech klíčů ani serverové potvrzení účtu tu není. Počet U/glykémie se zde nevypočítává.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-aa4f2a4469e2d659"></a>
### `GlucoBiteUnpairRequest`

**ID:** `SYMBOL-aa4f2a4469e2d659` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairingFg.mc:277`

```text
class GlucoBiteUnpairRequest
```

Uchová token pro jednorázový foreground požadavek jeho vlastního serverového odvolání.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Objekt nese pouze _token, neserializuje jej do veřejné diagnostické zprávy a nenese generaci. Modul drží referenci v _req. Nativní síťový callback je asynchronní; z konstrukce objektu neplyne odvolání nebo doručení.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-5dbfbae8a2ced7f2"></a>
### `GlucoBiteUnpairRequest.initialize`

**ID:** `SYMBOL-5dbfbae8a2ced7f2` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairingFg.mc:283`

```text
function initialize(token as Lang.String)
```

Zachová předaný token pro hlavičku odvolávacího requestu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Povinný String jen přiřadí do pole; sám nezakládá síť, neověřuje JWT a nemaže místní přístup. Prázdný token obvykle předem odmítá revokeToken, constructor vlastní kontrolu nemá.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-48d35278bd32e9d7"></a>
### `GlucoBiteUnpairRequest.send`

**ID:** `SYMBOL-48d35278bd32e9d7` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairingFg.mc:288`

```text
function send() as Lang.Boolean
```

Pokusí se o POST unpair s předaným tokenem v Bearer hlavičce.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Používá URL_UNPAIR, null tělo a JSON odpověď, callback onResponse. Nepředává cizí token nebo jti v těle; server identitu bere z ověřeného přístupu. Bezvýjimečné API dává true, synchronní chyba volá Pairing.abort a false. Nečeká synchronně na revoked a případná chyba abort může změnit návratovou cestu. Tím se nedokládá skutečné odvolání na serveru.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

<a id="symbol-0e7b745ac23b8157"></a>
### `GlucoBiteUnpairRequest.onResponse`

**ID:** `SYMBOL-0e7b745ac23b8157` · **Umístění:** `garmin-widget/GlucoBiteWidget/source/GlucoBitePairingFg.mc:319`

```text
function onResponse(responseCode as Lang.Number,
            data as Lang.Dictionary or Lang.String or Null) as Void
```

Zaznamená odvolávací výsledek a požádá foreground o aktualizaci.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Kód a data předá handleResponse s REQ_UNPAIR v catch, pak notifyDone. Datové pole revoked se v klientském handleru nevyhodnotí; _onUnpair ukládá raw kód. Nevrátí token do aktivní storage, nepřepisuje zdravotní cache a nemá vlastní Background.exit. Není potvrzením úspěchu celého předchozího lokálního odpárování.

**Ověření:** Individuální čtení původního těla a potřebných vazeb; zdrojový přezkum bez nového vykonaného Monkey C, úložiště, sítě, tokenu nebo zařízení.

**Souvislosti:** [Výklad klienta](../../technika/garmin-parovani-klient.md) · [Postup párování](../../uzivatel/garmin-parovani.md) · [Server](../../technika/garmin-parovani-server.md) · [Index](../README.md) · [Rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

