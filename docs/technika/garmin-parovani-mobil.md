# Telefonní krok párování Garminu

[Postup pro uživatele](../uzivatel/garmin-parovani.md) · [Serverové párování](garmin-parovani-server.md) · [Hodinkový klient](garmin-parovani-klient.md) · [Reference stránky](../reference/mobile/garmin-parovani-stranka.md) · [HTTP klient a odpovědní modely](../reference/mobile/garmin-parovani-api-klient.md)

Telefonní stránka propojuje kód z displeje hodinek s přihlášeným účtem GlucoBite. Vlastní dočasný vstup a dva potvrzovací dialogy: kontrolu modelu před párováním a kontrolu následku před odpojením zařízení. Krátký párovací kód, spojka `pairing_id`, evidovaný device token a hodinkové potvrzení účtu jsou čtyři různé věci. Telefon v současné cestě device token nevyzvedává a neukládá.

Vlastníkem této stránky je oblast Garmin a autentizace zařízení. Popis vychází z celého současného `GarminPairPage` včetně všech 48 definic a 11 doplňkových polí. Byl ověřen proti zdroji, nikoli novým telefonním průchodem. [Doložená vydání, sestavení a instalace](../zmeny/vydani.md) mají oddělené důkazy.

## Dosažení a sestavení závislostí

`HealthHubPage` otevírá `/garmin-pair` řádkem **Připojit hodinky Garmin**. Stejnou route vrací připojovací akce pro datový zdroj Garmin. `AppRouter` vytváří `const GarminPairPage()`; jeho přesměrování vyžaduje přihlášení a dokončený průvodce. Výběr „používám / pauza / nepoužívám“ ve zdrojích dat je popisná vrstva a není odpojením tohoto tokenu.

`injection.dart` registruje singleton `GarminPairApiClient(dio: apiClient.dio)`. Stránka jej při prvním použití získá přes GetIt, případně použije klienta vloženého v konstruktoru pro test. Vložené hodiny slouží filtrování a textům kontaktu; nevytvářejí odpočet párování. Texty vlastní stránky jsou české literály, zatímco názvy řádku v hubu již pocházejí z lokalizace.

Sdílený `ApiClient` přidává CookieManager, AuthInterceptor a ErrorTelemetryInterceptor. V této konfiguraci není obecné logování těla požadavku. Stránka sama nevypisuje kód ani `pairing_id`. Chybová telemetrie čte výřez odpovědi, metodu, cestu a typ chyby; nelze z toho udělat tvrzení, že celá HTTP cesta nemá logy. Při předávání podkladů se skutečné kódy a tokeny nesmějí doplňovat do snímků.

## Celý tok a jednotlivé hranice úspěchu

```mermaid
sequenceDiagram
    participant H as Hodinky
    participant S as Server
    participant T as Telefonní stránka
    H->>S: pair-init(device_id, model)
    S-->>H: Kód a čas platnosti
    T->>S: pair-lookup(code), uživatelský přístup
    S-->>T: Model, pairing_id, zbývající sekundy
    Note over T: Člověk zkontroluje vlastní kód a model
    alt Zrušit nebo zavření dialogu
        Note over T: Žádný pair-confirm; pole zůstává
    else Výslovné Spárovat
        T->>S: pair-confirm(tentýž code, pairing_id)
        S-->>T: Potvrzení vazby párovacího řádku
        T->>S: Jedno načtení device-tokens
        S-->>T: Seznam může být ještě prázdný
        H->>S: Samostatný pair-poll
        S-->>H: Device token a nápověda účtu
        Note over H: Místní Potvrď účet a aktivace widgetu
        T->>S: Ruční Obnovit podle potřeby
    end
```

`_submit` nejprve ověří místní délku. Úplný kód zachytí do lokální proměnné před prvním čekáním. Do confirmu jde tentýž řetězec a `pairing_id` z jeho lookupu. Pozdější změna textu proto nezmění právě schvalovaný kód. `_claiming` zůstává true i po dobu otevřeného dialogu.

Model v dialogu je popisek odvozený z údaje hodinek. Známá označení mapuje klient na obchodní název, neznámý neprázdný údaj ukáže po trim beze změny a null doprovodí upozorněním. Chybějící model potvrzení nezakazuje. Model není kryptografickým dokladem vlastnictví; rozhodující uživatelská kontrola zahrnuje kód právě viditelný na vlastních hodinkách.

False i null z dialogu vedou k warning a návratu bez confirmu a bez nového načtení zařízení. Nejde o odvolání dřívějších tokenů nebo smazání init řádku založeného hodinkami. Lookup sám nemění vazbu párovacího řádku, ale jeho router spotřebuje rozpočet pokusů a zapisuje provozní událost bez kódu.

Po úspěšném confirmu telefon vymaže vstup, vypne busy a zobrazí **Potvrzeno**. Preferuje model z confirm odpovědi; pokud chybí, ponechá label lookupu. Oba modely navzájem neporovnává. Pak jednou načte seznam zařízení. Nečeká na ready, nevytváří periodický poll a nepřidává další refresh při návratu do popředí. Potvrzený párovací řádek ještě není device token v seznamu; token server vydává při samostatném vyzvednutí hodinkami. Ani jeho evidence v telefonu sama neprokazuje následné místní potvrzení účtu na hodinkách.

## Místní stav a životní cyklus

| Pole nebo skupina | Výchozí hodnota | Význam a změna |
|---|---|---|
| `api`, `clock` | null | Volitelné testovací závislosti widgetu; běžná route je nepředává. |
| `_api` | Vybrán lazy | Jedna late final reference na klienta pro tento State. |
| `_codeCtrl` | Prázdný controller | Dočasný text; clear až po potvrzeném confirmu, dispose při zániku stránky. |
| `_claiming` | false | Ochrana druhého párovacího průchodu a zámek vstupu, nikoli seznamu a odpojení. |
| `_claimError` | null | Neúplnost nebo chyba lookup/confirm. |
| `_claimWarning` | null | Zrušení dialogu; přetrvá do dalšího úplného pokusu. |
| `_claimSuccess` | null | Přijatý telefonní confirm, nikoli hotový end-to-end provoz. |
| `_devices` | Prázdný seznam | Poslední úspěšná odpověď serveru, zachovaná i při pozdější chybě. |
| `_devicesLoading` | true | Načítací obrazovka karty, nikoli mutex či počet běžících GET. |
| `_devicesError` | null | Chyba seznamu nebo odpojení, která se může zobrazit vedle dřívějších řádků. |

`initState` přidá controller listener a zahájí první `_loadDevices` bez await. `dispose` listener odstraní a controller uvolní; nerozesílá odvolání a nemá CancelToken pro rozběhnutá HTTP. Pozdní síťové větve kontrolují mounted před změnou UI. To nezruší již provedený serverový commit.

`_onCodeChanged` používá skutečně prázdné tělo setState: změněný text už je v controlleru a obal pouze požádá o build. Editace automaticky nemaže hlášky. Neúplné klávesnicové odeslání zapíše error a vymaže success, avšak ponechá warning. Nový úplný pokus vymaže všechny tři zprávy.

## Pravidla vstupu, délky a časů

<a id="claim-gate"></a>
### CALC-GARMIN-MOBILE-CLAIM-GATE

Jde o vlastní technické prezentační pravidlo, bez klinického významu. Vstupem je text controlleru a bool busy. Sdílená sanitizace z klienta převede text na velká písmena, vybere znaky abecedy `ABCDEFGHJKMNPQRSTUVWXYZ23456789` a vezme nejvýše osm. Formátovací obal vloží oddělovač po čtvrtém znaku. Tlačítko je povolené právě tehdy, když `!_claiming && _bareCode.length == 8`. Klávesnicové dokončení jde do stejného `_submit`, kde je brána ověřena znovu.

Formátovač nepřebírá oldValue ani původní selection/composing. Vrací nový TextEditingValue a kurzor umístí na konec. Vypuštěný znak se nenahrazuje podobným znakem; přebytečné povolené znaky se oříznou. Osm znaků zaručuje pouze místní formátovou úplnost, nikoli existenci, vlastníka, serverovou expiraci nebo nepoužitost.

Server novému kódu přiřazuje pět minut. Lookup poskytuje zbývající sekundy, ale stránka je nečte pro odpočet ani místní odmítnutí. Dlouhé čtení dialogu může skončit odmítnutím při confirmu. Na hodinkách platí samostatná [pravidla odpočtu a čekající aktivace](garmin-parovani-klient.md#kod-ttl); telefonní stránka je nereplikuje.

<a id="device-active"></a>
### CALC-GARMIN-MOBILE-DEVICE-ACTIVE

Stránka používá již existující `GarminDevice.isActive(now)`: odvolané zařízení se vyloučí, bez expirace se lokálně přijme, jinak je aktivní pouze při `expiresAt > now`. Přesná rovnost už je neaktivní. Null po neplatném parsování času proto nesmí být vykládán jako nově ověřená neomezená serverová platnost.

GET vrací všechny evidované device tokeny účtu v pořadí created_at sestupně, včetně odvolaných. Telefon zachová pořadí a zobrazí jen místně aktivní řádky. Nemá další filtr `device_type`; popisek modelu, Garmin prefix a ikona nejsou samostatnou typovou nebo kryptografickou kontrolou. Starší přístupy bez evidence jti v tomto seznamu být nemusejí. Prázdný bezchybový seznam tedy není univerzální inventurou všech historických přístupů.

<a id="last-contact"></a>
### CALC-GARMIN-MOBILE-LAST-CONTACT

Vstupem je nullable lastSeenAt a nyní. Pro null se zobrazí **Zatím se neozvalo**. Záporný rozdíl i rozdíl menší než jedna celá minuta zobrazí **Naposledy se ozvalo právě teď**. Pod 60 minutami se použije celé `inMinutes`, pod 24 hodinami celé `inHours` a dále celé `inDays`. Rovnost jedné minuty přechází na minuty, rovnost hodiny na hodiny a rovnost dne na dny. Jde o vlastní zobrazovací hranice; nejsou klinickým prahem kvality dat.

Čas kontaktu může server aktualizovat v batch i current cestě, i při current odpovědi 204 bez použitelné glykémie. `touch_last_seen` však zápis omezuje na dosud null údaj nebo `last_seen_at < now − 1 hodina`; přesná hodinová rovnost ještě nevyhoví. Zápis navíc při chybě pouze zaloguje selhání a nevyhodí je volajícímu. Zobrazený kontakt tak může zůstávat starší i při pokračující komunikaci. Nejde o čas posledního CGM měření, důkaz uploadu nového vzorku nebo nepřetržité funkce pozadí. Čas se čte při sestavení řádku, bez tickeru; také filtr expirace se změní až při dalším sestavení. Pro některé jiné diagnostické endpointy server záměrně kontakt neaktualizuje, proto obecná věta „každý request“ není přesná.

## Obnova, odpojení a částečný výsledek

`_loadDevices` ihned ukáže loading a vymaže předchozí chybu, ale stará `_devices` ponechá. Při úspěchu seznam nahradí; při chybě vypne loading a ukáže warning i staré aktivní řádky. Je-li cache prázdná a GET selhal, místo tvrzení „žádné hodinky“ ukáže chybu. Chyba seznamu a chyba párování mají oddělená pole; jedna nemusí blokovat druhou část stránky.

Odpojení se týká ID jednoho evidovaného tokenu. Dialog předem říká následek a ponechání už uložených dat. Po true server nastaví revoked_at pro vlastní dosud neodvolaný token a router commitne, pak teprve odpoví. Telefon po odpovědi ukáže SnackBar a načte seznam. Ztracená odpověď může dát chybu telefonu i po odvolání; nové načtení je potřebné pro kontrolu. Další DELETE již odvolaného řádku může vrátit 404. Odpojení samo nevypíná telefonní alarmy, nemaže historii a neodstraní okamžitě offline cache displeje hodinek.

| Částečný výsledek | Co lze říct | Co ještě ověřit |
|---|---|---|
| Lookup prošel, dialog otevřený | Telefon našel podklad k modelu a spojku kódu. | Člověk ještě nerozhodl a kód může mezitím vypršet. |
| Confirm odpověděl úspěšně | Server přijal vazbu párovacího řádku. | Vyzvednutí tokenu, potvrzení účtu a skutečný provoz widgetu. |
| Success a chyba seznamu současně | Telefon má confirm odpověď, ale ne aktuální seznam. | Ruční Obnovit a displej vlastních hodinek. |
| DELETE odpověděl, GET selhal | Odvolání bylo přijato, následná kontrola seznamu selhala. | Obnovený seznam; staré řádky na telefonu nejsou novým serverovým stavem. |
| Confirm nebo DELETE skončil síťovou chybou | Telefon nemá potvrzenou odpověď. | Serverová akce už mohla být commitnutá; UI chyba není rollback. |

## Chyby, účet a souběh

Lookup statusy 400/404/422 mapuje na neplatný nebo prošlý kód; confirm stejné statusy mapuje na vypršení během dialogu. Druhá formulace je širší než přesná diagnóza: server může odmítnout i už potvrzený kód, nesprávné pairing_id nebo jiný neplatný vstup. Oba kroky mají vlastní větu pro 429. Ostatní chyby překládá společný `describeApiError`; nejprve může použít smysluplnou serverovou zprávu, jinak síťovou nebo obecnou větu.

Lookup a confirm jsou chráněné vlastním catch, ale samotné vytvoření/čekání dialogu a pozdější UI práce nejsou celé obalené finally. Komentář „cokoli se pokazí skončí větou“ proto není neomezenou zárukou každé frameworkové výjimky. Dialogová chyba může ponechat _claiming true do zániku State.

Každý seznamový GET může doběhnout v jiném pořadí, než začal. Loading není zámek a není request-ID; starší odpověď může přepsat novější. Ani Odpojit nemá per-device busy. To jsou podmíněné meze zdroje, nikoli nově pozorovaný incident.

AuthInterceptor čte aktuální přístupový token při odesílání. Obecné zachycení generace tokenu chrání jeho 401 obnovu; automaticky neoznačuje každý obyčejný request původním účtem. `GeneraceUctuPozadavku` je opt-in a GarminPairApiClient jej nepřidává. Stránka sama nezachytí generaci před lookupem, dialogem nebo načtením seznamu. Pokud by stejný State zůstal živý při změně identity mezi kroky, nemá vlastní kontrolu původního účtu. Běžné odhlášení zároveň aktivuje router redirect a může State odstranit. Tuto mez proto nevydáváme za důkaz, že běžné přepnutí účtu ponechává dialog nebo že došlo k cizímu připojení. Pro uživatele je správné párování dokončit v jednom ověřeném účtu; při změně účtu začít znovu s vlastním novým kódem.

## Důkaz a návaznosti

Celý widgetový test telefonní stránky dokládá zdrojové záměry formátování, povinného dialogu, nezavolání confirm po zrušení, zobrazení modelu, českých chyb a předchozího varování při odpojení. Přítomnost testu není nový úspěšně vykonaný případ. Při této dokumentaci se nespouštěl Flutter, aplikace, server ani skutečné párování. Ručně odvozená očekávání a nový rozsah metadata kontrol jsou uvedené v [evidenci dokumentace](../vyvoj/overeni-dokumentace.md).

Podrobnosti jednotlivých symbolů a polí jsou v [referenci stránky](../reference/mobile/garmin-parovani-stranka.md). Jednorázovou spotřebu kódu, samostatný commit vydání tokenu, omezení pokusů a starší kompatibilní protokol vlastní [serverová kapitola](garmin-parovani-server.md). Uživatel pokračuje podle [jediného párovacího návodu](../uzivatel/garmin-parovani.md) a [dokončení v otevřeném widgetu](../uzivatel/garmin-otevreny-widget.md).
