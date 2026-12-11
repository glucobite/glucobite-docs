# Párovací klient v hodinkách Garmin

[Postup pro uživatele](../uzivatel/garmin-parovani.md) · [Serverová část](garmin-parovani-server.md) · [Životní cyklus widgetu](garmin-zivotni-cyklus.md) · [Reference klienta](../reference/garmin/parovani-klient.md) · [Zdravotní cache](garmin-current-cache.md)

Párování má dvě lidská potvrzení. Telefon nejprve potvrdí model hodinek pro právě zadaný kód. Hodinky potom vyzvednou token, ale pouze jej odloží: člověk ještě musí v plné view zkontrolovat účet. Teprve tato foreground cesta zapíše nový aktivní jwt_token. Přijatá HTTP odpověď, čekající token a aktivní přístup jsou různé stavy.

Tento výklad pokrývá 54 deklarací GlucoBitePairing a GlucoBitePairingFg včetně request tříd. Všechny nové karty jsou zdrojově ověřené, bez vykonaného Monkey C, skutečných tokenů, storage, sítě nebo zařízení. Backendové kontrakty mají vlastní dřívější důkazy; čtení jejich vazeb zde není novým spuštěním serverové sady.

## Vlastníci stavu

| Část | Vlastní odpovědnost |
|---|---|
| GlucoBitePairing | Kód/expirace, pending token, časové brány, lokální zpráva a diagnostika requestu; modulu dovoluje background anotace sdílenou cestu. |
| GlucoBitePairRequest | Parametry jednoho init/poll requestu a rozlišení background/foreground dokončení. |
| GlucoBitePairingFg | Výslovné potvrzení, aktivace, odmítnutí a pokus o serverové odvolání. |
| GlucoBiteUnpairRequest | Předaný token pro jednorázový POST unpair. |
| WidgetView a potvrzovací delegát | Zobrazení maskovaného účtu a odpověď člověka; samotný přechod view není potvrzení všech zápisů. |
| Server a telefon | Založení, lookup, uživatelské potvrzení a jednorázová spotřeba kódu, vydání a ověření tokenu. |

Pojmenované hodnoty v Application.Storage zahrnují aktivní jwt_token, needs_pairing, code/expiraci, pending token/hint/čas, busy/druh, cooldown a generaci. Nejde o jednu transakční strukturu. Samotná přítomnost řetězce nebo markeru neověřuje podpis JWT, skutečného vlastníka ani serverové odvolání.

## Celý průchod a rozdíl popředí/pozadí

```mermaid
flowchart TD
    W["Plný widget bez použitelného přístupu"] --> I["POST pair-init: device_id/model"]
    I --> C["Kód a místní expirace na hodinkách"]
    C --> M["Telefon: lookup → potvrzení modelu"]
    C --> P["Hodinky: pair-poll pro code/device_id"]
    M --> P
    P -->|202| K["Cooldown, další povolený poll"]
    K --> P
    P -->|200 + token| T["Pending token, nikoli nový aktivní JWT"]
    T --> H{"Člověk potvrdí účet v hodinkách?"}
    H -->|Ano, token ještě místně použitelný| A["Aktivace a pokus úklidu staré cache"]
    H -->|Jiná odpověď| R["Zahodit pending/kód; nové párování"]
```

TryPair kontroluje foreground povolení, čekající token, potřebu párování, busy a cooldown. Má-li dosud platný kód, může provést poll i z background. Bez platného kódu background nový init nezaloží; pro nový kód je potřeba otevřít plný widget. Sekundový ticker pouze dává příležitost zavolat tuto logiku a překreslit odpočet, neprovádí HTTP každou sekundu.

Init/poll mají JSON tělo a nepoužívají Bearer přihlášení. Init posílá device_id a model, poll device_id a kód. Telefonní confirm má oproti tomu uživatelský JWT a povinné pairing_id z lookupu. Serverový poll vrací 202 při čekání, 200 s vydaným přístupem, 400 při neplatnosti nebo 429 při omezení. Platnost a jednorázová spotřeba jsou podrobně v [serverové kapitole](garmin-parovani-server.md).

## Klíčové lokální predikáty

HasToken uznává neprázdný String, ne jeho kryptografickou platnost. NeedsPairing znamená jakoukoli nenull značku, nikoli jen bool true. ShouldPair blokuje nový request při pending tokenu; jinak jej dovolí bez aktivního tokenového řetězce nebo při needsPairing. IsPairing navíc zahrnuje busy a platný kód, takže true může znamenat jen čekání na člověka.

EnableForeground nastaví modulový flag. Sám nic neposílá a v tomto modulu nemá protilehlé resetování při onHide. Skutečný životní cyklus volání a zastavení tickeru vlastní view. Tento flag není samostatná autentizace nebo nárok na účet.

<a id="kod-ttl"></a>
## Místní platnost kódu

**CALC-GARMIN-CLIENT-CODE-TTL** přijímá expires_in_seconds z init odpovědi. Number použije přímo, Float převede na celé číslo, jiné nebo chybějící hodnotě dá 300 s. Výsledek omezí na uzavřený interval 30..3600 s. K přijatému místnímu now jej přičte jako expiraci.

LiveCode vrátí neprázdný uložený kód pouze při `expiration > now`. Přesná rovnost už je neplatná. Kód s chybějícím/nečíselným časem není živý. Toto je místní odpočet; nezaručuje platnost serveru po síťovém zdržení nebo nesouladu hodin. Klient formát neprázdného kódu z odpovědi znovu nevaliduje.

Zdrojově odvozené příklady: TTL 10 se omezí na 30 s, chybějící TTL dá 300 s a 4000 se omezí na 3600 s. Tyto ilustrace nejsou vykonané Monkey C testy. Současný serverový pětiminutový kód není důvod předpokládat, že klient nemá vlastní normalizační pravidlo.

<a id="cekani-a-aktivace"></a>
## Čekající token a aktivace účtu

**CALC-GARMIN-CLIENT-PENDING-ACTIVATION** odlišuje přijetí od aktivace. StashToken uloží token, volitelný user_hint a čas přijetí; kód zahodí a nastaví vysvětlení čekání. Do aktivního jwt_token v této větvi nezapisuje.

PendingToken vyžaduje Number čas a neprázdný String. Rozdíl místního nyní a přijetí musí být menší než 86400 s; přesná 24 h hranice je již neplatná. Budoucí uložený čas nemá vlastní odmítnutí, takže záporný rozdíl může tuto místní použitelnost prodloužit. Helper neověřuje podpis nebo serverovou expiraci tokenu.

ConfirmPending bez použitelného čekajícího tokenu zkusí úklid a vrátí false. Jinak zavolá aktivaci a po ní zahodí pending. Aktivace má toto pořadí:

1. Best-effort posun pair_gen.
2. Zápis nového aktivního jwt_token a odstranění vybraných repair/recheck/error/send/cool stop.
3. Čtyři samostatně chráněné pokusy: reset current, fronty, kurzorů a aktivit.
4. Hint, čas párování, zahození kódu a odstranění zprávy.

Aktivní token tak může existovat před dokončením úklidu. Některé výjimky pozdější kroky přeskočí a resety mají tiché chybové větve. Není zde celkový rollback nebo potvrzené čtení všech klíčů. True z confirmPending nezaručuje úspěch každého resetu a view jeho boolean nepoužívá jako důkaz aktivace. Kontrola musí zahrnout skutečný následný stav.

RejectPending pouze zahodí čekající údaje/kód, odstraní cooldown a nastaví zprávu. Neprovádí serverové unpair a nemaže případný dřívější aktivní jwt_token. Odmítnutí čekajícího účtu proto není stejné jako odvolání všech dosavadních přístupů zařízení.

<a id="request-brany"></a>
## Busy, cooldown a chybové výsledky

**CALC-GARMIN-CLIENT-REQUEST-COOLDOWN** používá epochové sekundy a intervalové sekundy. Busy značka má měkkou hranici 120 s: při rozdílu menším 120 je rozpracovaná, rovnost už neblokuje. Budoucí čas také blokuje. Nejde o dotaz na skutečně ukončený HTTP požadavek.

| Odpověď nebo událost | Další lokální brána |
|---|---|
| Init 200 s neprázdným kódem. | Poll nejdříve za 10 s. |
| Poll 202. | Další poll nejdříve za 10 s. |
| Init 429. | Cooldown 600 s. |
| Poll 429. | Cooldown 300 s. |
| Poll 400. | Zahození kódu a cooldown 30 s; nový init jen z popředí. |
| Nečekaný obsah 200 nebo běžná chyba spojení. | Zpráva a cooldown 120 s. |
| Synchronní selhání init/poll makeWebRequest. | Abort zkusí odstranit busy a nastavit 120 s. |

TryPair porovnává `now < cooldown`: rovnost deadline už dovolí pokračovat přes další brány. Samotný helper nevynucuje síť, pokud dál nevyhoví stav. Přítomnost kódu, zprávy nebo busy není potvrzením úspěšného spojení.

Request objekt drží kind/code/fromBackground. Callbacky těchto párovacích tříd nemají vlastní zachycenou generaci nebo request-ID porovnání. HandleResponse nejprve maže globální busy/kind a pak rozděluje odpověď. Tento rozsah se nesmí zaměnit s generací v Current.store, která chrání jiné, zdravotní odpovědi. Popsaná mez není zde pozorovaným skutečným souběhem.

Při background odpovědi následuje Background.exit(null), při foreground notifyDone. NotifyDone chybu vyvolaného callbacku pohltí. Změněná view ani zmizení busy proto samy nejsou serverovou doručenkou nebo potvrzením účtu.

<a id="opakovane-overeni"></a>
## Šestihodinová kontrola dříve odmítnutého tokenu

**CALC-GARMIN-CLIENT-TOKEN-RECHECK** je zvláštní projektová kadence, ne obecná doba platnosti JWT. ShouldRecheckToken bez needsPairing vrací false. Bez Number časové stopy ji zkusí založit na nyní a také vrátí false. Je-li now před stopou, kontrolu nepovolí. Jinak dovolí pokus při rozdílu nejméně 21600 s včetně hranice.

NoteTokenRecheck zapisuje čas pokusu, ne doklad autorizace. Tyto helpery samy nevykonají nový HTTP ani nepotvrdí, že se opravil server. Volající background cesta má vlastní podmínky; uživatelské nové párování je samostatný postup.

## Lokální odpárování a serverové odvolání

Diag před místním úklidem zachytí dřívější token a později jej může předat revokeToken. Ten prázdný řetězec odmítne. Pokud běží párovací nebo čerstvý datový send, zapíše stav SKIPPED a nic neodešle. Jinak založí UNPAIR request a přístup předá v Bearer hlavičce k POST bez těla. Server bere ověřené jti, nikoli token nebo uživatele z tohoto těla.

Diagnostické pole může mít lokální hodnoty SENDING 1, SKIPPED 2, THROWN 3, nebo později raw HTTP kód. Nelze je všechny číst jako HTTP odpovědi. Klientský _onUnpair pouze uloží kód a čas; odpovědní revoked boolean nevyhodnocuje. True z send znamená bezvýjimečné předání síťovému API, ne skutečné zneplatnění na serveru.

Synchronní chyba odvolání nepřidává běžný párovací cooldown nebo stejnou chybovou zprávu jako init/poll. Lokální odpárování se kvůli nedoručenému odvolání automaticky nevrací. [Uživatelská kontrola zařízení](../uzivatel/garmin-parovani.md) vysvětluje samostatné serverové odpojení z telefonu.

<a id="device-id"></a>
## Identita instalace a technický model

**CALC-GARMIN-CLIENT-DEVICE-ID** popisuje formát značky instalace. DeviceId vrátí libovolný neprázdný uložený String. Bez něj zkusí vytvořit prefix ciq- a pět bloků po šesti znacích abecedy 0–9a–z, celkem 34 znaků. Podklad každého bloku kombinuje dostupné PRNG a systémové hodnoty maskované 31 bity.

_base36 zapisuje nejméně významné pozice napřed a výsledek neobrací. Není to běžný lidský zápis čísla, ale pevný formát značky. Kvalita či počet skutečných entropických bitů tím není změřená. Garmin popisuje Math.rand jako pseudonáhodné číslo a srand jako počáteční stav generátoru: [Toybox.Math](https://developer.garmin.com/connect-iq/api-docs/Toybox/Math.html). Tento identifikátor není přístupový token ani doložený kryptografický secret.

Zápis device_id je best effort. Pokud storage nezachová hodnotu, další volání může značku vytvořit znovu; trvalost není zaručená samotným návratem deviceId. Server požaduje při poll shodu identity s kódem. DeviceModel používá dostupné partNumber, jinak unknown; nejde o potvrzení člověkem ani úplnou mapu obchodních názvů.

<a id="zpravy"></a>
## Zprávy a omezení opakovaných zápisů

**CALC-GARMIN-CLIENT-MSG-WRITE** neoznačuje úspěch requestu. Pro stejný text a existující Number čas vynechá zápis při `now−oldAt < 1800s`; přesná hranice už zapisuje. Budoucí stará stopa také může opakovaný zápis vynechat. Je to četnost zápisu, ne samo pravidlo viditelnosti zprávy na obrazovce.

Čtečky _num a _str vracejí při storage chybě null. _num přijímá pouze Number, nepřevádí Float; _str pouze neprázdný String a neprovádí trim nebo formátovou validaci. Null proto může znamenat chybějící podklad i chybu čtení. Mapování _netText je klientský popis kódu, nikoli nově provedená diagnóza konkrétního telefonu nebo serveru.

## Rozsah ověření

Celá dvě primární těla, potřební volající a příslušný serverový router byly čtené. Vyvážený lexer našel 54 deklarací se stejnými 54 původními ID. Registry vykonaných aplikačních případů se tím nezvyšují. Neproběhlo párování, odvolání, čtení skutečného tokenu, zařízení nebo klinické ověření. Podrobnosti a zdrojové ilustrace mají [samostatný důkazní rozsah](../vyvoj/overeni-dokumentace.md#overeni-garmin-parovani-klient-20261024).

[Info.pairStatus](garmin-zobrazeni.md#parovaci-zpravy) je navazující čtenář viditelnosti: zprávu skryje až při stáří nad 1800 s a bez časové stopy ji nezobrazí. POLL a UNPAIR potlačí v zobrazovacím busy. Toto pravidlo je samostatné od četnosti zápisu _setMsg.
