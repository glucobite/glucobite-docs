# Připojení Oury v mobilní kartě

[Uživatelský postup](../uzivatel/oura.md) · [Klient a serverové rozhraní](oura-pripojeni-a-klient.md) · [Serverové ověření a import](oura-provider-auth.md) · [Všech 38 vlastních jednotek a jejich pole](../reference/mobile/oura-pripojovaci-dlazdice.md)

`OuraConnectionTile` je obsah rozbalovací položky **Oura Ring** v **Menu → Zdraví & wearables**. Nepřipojuje telefon přímo k prstenu. Získá přihlašovací adresu z vlastního backendu, předá ji externímu prohlížeči a potom se backendu ptá na diagnostický stav. Ruční stažení a odpojení jsou další samostatné serverové operace. Widget do telefonu nepřebírá ani neukládá Oura access/refresh token.

Tato kapitola doplňuje konkrétní UI logiku k existujícímu klientskému a serverovému výkladu. Nedokumentuje znovu jejich všechny funkce ani pravidelný sběr; ten má [samostatný tok](oura-synchronizace.md). Samotná dostupnost tlačítka neprokazuje dostupnost backendu, souhlasu, účtu nebo dat v Oura cloudu.

## Kdy se obsah opravdu načte

HealthHubPage předává konstantní child do `_ExpandableMenuTile`. Obal je zpočátku sbalený a dítě do stromu přidává pouze ve své rozbalené větvi. První status GET proto spouští až `initState` skutečně vloženého dítěte, ne pouhé vytvoření const konfigurace v parent buildu.

Při vložení State přihlásí WidgetsBinding observer a zavolá `_loadStatus` bez await. Úvodní `_loading=true` zatím ukazuje **Načítám Oura Ring...**. Po odpovědi nebo zachycené chybě se loading vypne. Pozdější reload jej znovu nezapíná.

Sbalení položky vyjme dítě ze stromu a jeho State zanikne. `dispose` odstraní observer; probíhající HTTP nebo serverové zpracování nezruší. Po novém rozbalení vznikne nový State, proběhne nový status GET a paměťové poznámky začnou znovu od null. Stejně se nelze spolehnout na zachování poznámky po opuštění stránky. Není to trvalý synchronizační protokol.

Odebrání widgetu neznamená ani zákaz všech budoucích vnějších kroků už zahájené metody. Pokud `_connect` právě čeká na login-url, po získání adresy může ještě zavolat launcher, protože mezi tímto await a launchUrl není mounted kontrola. Pokud `_sync` čeká na POST, může po jeho návratu ještě zahájit následný status GET: ten je mimo mounted blok pro poznámku. Jde o zdrojově doložené možnosti, nikoli pozorované události na telefonu.

## Čtyři otázky, které je potřeba oddělit

| Otázka | Co ji v tomto obsahu určuje | Co tím ještě není doloženo |
|---|---|---|
| Je integrace nastavená? | Poslední úspěšné `status.connected`; server tím rozlišuje přítomnost tokenového řádku | Platnost každého oprávnění, čerstvá noc nebo úspěch příštího stahování |
| Vyžaduje nové připojení? | Výslovné `needsReconnect==true` | Konkrétní příčina nenávratně nefunkčního tokenu; backend má časovou diagnostickou heuristiku |
| Jsou známá potřebná oprávnění? | Neprázdné grantedScopes a samostatné nullable SpO2 oprávnění | Úplnost měření a fungování provider služby |
| Proběhlo stažení nových měření? | Výsledek sync operace, následné hodnoty a jejich skutečné datum | Samotný connected badge nebo text počtu zpracovaných řádků to neprokazuje |

Každé zdejší `_loadStatus` volá přímý `getStatus` GET; nejde o devadesátisekundovou cache dashboard metod klienta. Když GET selže, `_loadStatus` ponechá dřívější status a connected, ale zapne unknown. Na obrazovce proto mohou být současně starý zelený badge a varování **Stav Oura se nepodařilo zjistit**. Není správné toto varování převést na jisté odpojení, ani naopak považovat starou zelenou barvu za čerstvé potvrzení. Text varování neuchovává přesný error; může jít také o klientský parse nebo nedostupnou registraci služby, ne jen o serverový timeout.

## Připojit a potvrdit změnu

Metoda `_connect` nejdřív zachytí původní connected a případný celý status do `_predOAuth`. Před prvním await nastaví connecting=true a vymaže poznámku. Pak postupuje takto:

1. `POST /api/v1/oura/login-url` získá `authorize_url` pro přihlášený účet.
2. URI předá `launchUrl` s požadovaným režimem `externalApplication`.
3. Výslovné false ze spuštění vyvolá konkrétní zprávu o neotevřeném prohlížeči a žádný polling. Výjimka má jinou chybovou větev s textem výjimky.
4. Při true začne opakovaně načítat status a porovnávat jej s předchozím snapshotem. True ze spuštění adresy není signál dokončení OAuth nebo návratu z prohlížeče. Podpora režimu závisí na platformě a launcher může podle svého kontraktu použít fallback.
5. Při přijatém potvrzení smaže snapshot i poznámku; zelený snackbar **Oura připojena ✅** ukáže jen při původně odpojené kartě. Při obnově připojené karty může být úspěch bez tohoto snackbar.
6. Při nepotvrzení ponechá radu dokončit přihlášení a obnovit stav. Nepotvrzeno není zjištěné selhání serverového callbacku. Finally po mounted zruší connecting flag.

Login-url a ruční sync mají deklarovanou serverovou bránu `THIRD_PARTY_INTEGRATIONS` vedle autentizace účtu. Souhlas GlucoBite a grants udělené v Oura jsou dvě různé podmínky. Skutečné vynucení souhlasu má vlastní [serverový výklad](souhlasove-brany.md); zdrojový default není potvrzení běžícího prostředí.

<a id="calc-oura-connection-confirmation"></a>

### Přesné pravidlo potvrzení

Čistý helper přijímá povinné pojmenované `OuraStatus? pred` a `OuraStatus ted`. Nullable pred se musí výslovně předat; nejde o nepovinný parametr.

1. `ted.connected=false` vrátí false.
2. `ted.needsReconnect=true` vrátí false.
3. `pred=null` nebo `pred.connected=false` po těchto kontrolách vrátí true bez požadavku na změnu expiry.
4. Pro dříve připojený pred musí platit alespoň jedna z těchto změn: ted má nenull **jiný text** expiresAt, pred měl needsReconnect=true, nebo SpO2 přešlo přesně false→true.

`expiresAt` je `String?`, nikoli DateTime. Helper neparsuje datum a nevyžaduje posun expirace dopředu. Kontroluje nenull, nikoli neprázdnost: i prázdný změněný řetězec by splnil tuto dílčí větev. To je izolovaná fault/legacy DTO mez; dnešní server při uloženém tokenu vydává isoformat expiraci. Helper také nevyžaduje scopesKnown nebo všechny grants. I jiné formátování stejného okamžiku splní textovou nerovnost. Null needsReconnect současného stavu neblokuje; dříve mrtvý pred tak může projít i při současném null, pokud už nejsou splněné první dvě odmítací podmínky. SpO2 přechod null→true není totéž co false→true. Jde o aplikační porovnání dostupných polí, nikoli kontrolu podpisu nového tokenu, příslušnosti odpovědi k účtu nebo dokončení konkrétního OAuth state.

Toto je technické pravidlo `CALC-OURA-CONNECTION-CONFIRMATION`, bez nového klinického algoritmu. Jeho ručně odvozené hrany jsou uvedené v příkladech níže.

<a id="calc-oura-connect-poll"></a>

### Co přesně znamená patnáct sekund

`_pollUntilConnected` předává společnému `pollUntil` interval jednu sekundu, timeout patnáct sekund, vlastní probe a mounted predicate. První probe začne hned. `_loadStatus` může běžnou chybu potlačit, ale probe kvůli unknown nebo null status vrátí false, takže se nepotvrdí starý status jen proto, že v RAM zůstal connected.

Helper kontroluje aktivitu před i po probe. Po dokončené probe nejdřív přijme true, teprve při false kontroluje wall-clock deadline a případně počká interval. Pomalý GET proto nemá touto hodnotou přerušenou Future a úspěšná odpověď může být přijatá i po patnácti sekundách. Interval je prodleva **po práci**, není to přesně jeden request za sekundu ani předem určený počet pokusů. Celá prodleva se nezkracuje ke zbývajícímu času. Když false probe skončí například ve 14,8 s, ještě proběhne celá prodleva 1 s; je-li State stále aktivní, další probe může začít přibližně v 15,8 s. V hlavičce smyčky není nová kontrola deadline před probe. Tyto časy jsou jen syntetické odvození. Sdílený Dio klient má zvlášť connectTimeout = 15 s a receiveTimeout = 15 s; ani tyto dílčí limity nejsou společný časový limit celého OAuth nebo tohoto pollingu. Posun systémových hodin může ovlivnit dobu okna. Jde o technické pravidlo `CALC-OURA-CONNECT-POLL`.

Polling začíná po dokončení launch Future, nikoli povinně až po dokončení autorizace. Při pomalejším přihlášení může doba pro ověřování proběhnout už během pobytu v prohlížeči. Na resumed widget jednorázově obnoví stav pouze při již varovné poznámce, !connecting a mounted. Běžný návrat bez warningu automatický refresh této karty nespouští.

## Obnovit stav

Tato akce dělá jediný GET a stejné potvrzovací porovnání. Neotevírá browser, nestahuje zdravotní data a nerozbíhá nový patnáctisekundový polling. Začátek zobrazí ověřování a zruší warn, výsledek poznámku vymaže nebo vrátí radu k novému ověření.

Tlačítko je součástí konkrétní nenull varovné connect poznámky, nikoli povinným prvkem každého unknown stavu. Při samotném selhání úvodního GET a null poznámce se neukáže. Nový GET pak přinese například sbalení a opětovné rozbalení karty, při kterém se vytvoří nový State. Nevymýšlí se zde samostatné tlačítko Uložit nebo jiný nepřítomný prvek.

## Ruční synchronizace

`_sync` nejdřív zapne svůj flag a awaituje `POST /sync`. Tato serverová cesta předává `days_back=3, force=true`, zatímco automatické stahování má jiný cooldown a tok. Widget rozlišuje následující precedence:

| První splněná větev | Trvalejší RAM poznámka a snackbar | Mez |
|---|---|---|
| isError | Neúspěch a návrh obnovit připojení; ok=false | Dřívější serverový účinek se chybovým textem nevrací |
| isSkipped | Přeskočeno s důvodem; ok=true | Neznamená nově stažená data |
| isPartial | Částečný výsledek, čtyři počty a jednotlivé chyby; ok=false | Úspěch jedné kategorie nedokládá úspěch chybové kategorie |
| Ostatní | Sync OK a čtyři počty; ok=true | Nepoužívá se přísnější isFullSuccess; neznámý status s prázdnými errors by prošel také |

Klient má isPartial také při neprázdné mapě chyb; při současném status=error nebo skipped však předchozí větev v UI vyhraje. Message má podle klienta přednostně `reason`, potom `message`. Dnešní ruční backend při nepřítomnosti tokenu vrací status=error; nelze sem bez rozlišení přenést samostatný stav not_connected z jiného endpointu.

Snackbar při ok trvá čtyři sekundy, při ne-ok osm. Poznámka ve State přežije snackbar, ale ukazuje se pouze v běžné connected větvi. Po zpracování vrácené odpovědi se ještě načte status, a to i po interpretované error/skipped/partial větvi. Toto volání stojí mimo mounted blok, takže po zániku State může ještě zahájit GET. Výjimka z POST nebo z jeho zpracování přesune řízení do catch bez tohoto následného GET. Jeho selhání může přidat unknown při zachování sync poznámky. Counts jsou zpracované řádky z odpovědi, nikoli čas posledního měření nebo povinně nové hodnoty; serverová omezení shrnuje [provider karta](oura-provider-auth.md).

Samotný ruční widget nevolá invalidaci cache Přehledu ani notifier těchto panelů. Úspěšný text proto není důkaz okamžitého překreslení všech souhrnů. Také nevyhodnocuje zdravotní význam HRV, teploty či skóre. Ty mají [samostatné odborné meze](../medicina/oura-hodnoty-a-stari.md).

## Odpojit

`_disconnect` awaituje POST a při mounted nastaví pouze `_connected=false`. Nečistí celý status, předchozí OAuth snapshot nebo poznámky a neposílá kontrolní GET. Catch je tichý a nedává vlastní chybu, což odpovídá již evidovanému `FIND-D3-04`. Ověření dalším otevřením karty je jiný krok než samotné klepnutí.

Serverová delegace v tomto rozsahu odstraňuje odpovídající tokenový řádek a případně commitne. Neodstraňuje tím všechny už uložené zdravotní tabulky ani nepředvádí vzdálené odvolání Oura session. Odpojení zde není výmaz historie nebo účtu GlucoBite.

<a id="calc-oura-tile-state"></a>

## Větve a souběh ovládání

Technické pravidlo `CALC-OURA-TILE-STATE` používá prioritu loading před ostatním a v connected větvi needsReconnect před scopes. Unknown je doprovodné varování, které může zůstat vedle dřívějšího stavu. Zelený badge, sync note a connect note jsou tři nezávislé informace.

| Akce / větev | Co ji zakazuje | Co to nezamyká |
|---|---|---|
| Connect a regrant | connecting | Přímé druhé volání metody nemá vstupní guard |
| Odpojit v mrtvé větvi | connecting | Není samostatný disconnecting flag |
| Odpojit v běžné connected větvi | Nemá zde busy guard | Může být dostupné během sync či připojovacího pokusu |
| Synchronizovat v běžné větvi | syncing | Nemá společný zákaz s connect/disconnect |
| Obnovit stav | connecting při existujícím warning prvku | Není samostatný refreshing mutex |

Mounted chrání jen použití State po await. Nenese account-generation ani pořadové číslo requestu. Pozdní status odpověď může přepsat výsledek jiné dřívější akce a bool flag není čítač několika překrývajících se volání. To jsou zdrojové meze metod; nebyl prokázán skutečný závod na účtu či telefonu. Vlastní příznaky nemají být v dokumentaci nazvané jednotným globálním lockem.

`_connect`, `_refreshStatus` a `_sync` mají úvodní setState před chráněnou try částí, případně bez vlastního try. _sync má konečný reset až za catch, nikoli ve finally; výjimka přímo v chybovém UI jej může přeskočit. Obyčejné serverové chyby uvnitř try mají popsané vlastní cesty.

## Rozsah ověření

Přečtený je celý současný vlastní zdroj, sedm tematických diffů a přesně vybrané caller/callee úseky. Převzatá úspěšná inventura má stejné whole SHA, nový parser neběžel. Původní raw obsahuje 38 jednotek včetně 19 callbacků; čtrnáct polí/konstant a devět parametrů se nepřičítá jako nové funkce.

Knihovní kontrakt spuštění URL je připnutý místní zdroj url_launcher 6.3.2. Pro mounted a synchronní setState jsou připnuté konkrétní řádky místního Flutter SDK; netvrdí se nová známá verze upstream nebo stav zařízení. Přečtené statické testy nejsou dnešním testovým během. Starší důkazy klienta/routeru a provideru zůstávají ve vlastních snímcích, nic se neopakovalo ani nepřipsalo novému widgetu.

Všechny následující situace jsou syntetické a **NOT_EXECUTED**. Nevznikl žádný skutečný GET/POST, OAuth URL/state/token, aplikace, widget render, telefonní průchod, screenshot ani klinické ověření. Datum a sestava konkrétní instalace se posuzují jen podle [společné matice vydání](../zmeny/vydani.md).


## Neprovedené modelové situace

Všech 50 příkladů je **NOT_EXECUTED**. Prvních 38 odpovídá jednotlivým jednotkám, dalších 12 výslovným hranám čistého potvrzovacího pravidla. Data, chyby a cesty jsou syntetické; žádná z funkcí ani test nebyly při tvorbě této tabulky spuštěné.

| Příklad | Syntetické vstupy | Ručně odvozené očekávání | Mez |
|---|---|---|---|
| <a id="oura38-ex-01"></a>**OURA38-EX-01 — Sbalená dlaždice** | HealthHub má expanded=false a const child konfiguraci. | Oura State ještě není vložený, proto jeho initState ani GET tímto child objektem nezačne. | Parent build v jiném okolí může mít jinou životnost; zde ověřen konkrétní obal. |
| <a id="oura38-ex-02"></a>**OURA38-EX-02 — Nezadaný klíč** | const OuraConnectionTile() bez key. | Widget má zděděný key=null, nepřijímá zde token nebo klienta. | Samotná konstrukce nepotvrzuje registraci GetIt. |
| <a id="oura38-ex-03"></a>**OURA38-EX-03 — Opětovné rozbalení** | Předchozí child byl sbalením odstraněn; parent jej vloží znovu. | Framework vytvoří nový State s výchozími RAM poli. | Starý lastSyncNote se tím automaticky nepřenese. |
| <a id="oura38-ex-04"></a>**OURA38-EX-04 — Dva různé busy flagy** | syncing=true a connecting=false v běžné connected větvi. | Sync tlačítko je zakázané, normální disconnect zůstává dostupný. | Nejde o důkaz, že se akce na skutečném telefonu opravdu překryly. |
| <a id="oura38-ex-05"></a>**OURA38-EX-05 — Init bez čekání na GET** | Při vložení hypotetický getStatus vrátí dosud nedokončenou Future. | Observer je registrovaný a initState skončí, UI zatím může zůstat loading. | Žádná taková Future ani request nebyly vytvořené při dokumentaci. |
| <a id="oura38-ex-06"></a>**OURA38-EX-06 — Zánik během pollingu** | Parent odstraní child, jeden status požadavek už byl odeslán. | Observer se odstraní; pozdější mounted brány omezí UI, samotný HTTP požadavek dispose neruší. | Nepopisuje skutečně pozorovaný request nebo účinek serveru. |
| <a id="oura38-ex-07"></a>**OURA38-EX-07 — Resumed bez warningu** | state=resumed, mounted=true, connecting=false, connectNoteWarn=false. | Vrátí se bez refresh; nejde o obecný GET při každém resumed. | Jiné komponenty mohou mít vlastní foreground práci. |
| <a id="oura38-ex-08"></a>**OURA38-EX-08 — Pozdější GET chyba** | Dřívější status byl connected=true, další getStatus vyhodí chybu. | Ponechá starý status/connected a nastaví unknown=true/loading=false. | Zelený badge se může zobrazit spolu s varováním; to není nové potvrzení spojení. |
| <a id="oura38-ex-09"></a>**OURA38-EX-09 — Úspěšné connected=false** | Zachycený status.connected=false, State mounted. | Closure uloží celý status, connected=false, unknown=false a loading=false. | Sama neposílá další síť ani nesmaže historické řádky. |
| <a id="oura38-ex-10"></a>**OURA38-EX-10 — Catch neodpojí** | Před closure connected=true, loading=true. | Po closure unknown=true a loading=false, connected zůstane true. | Konkrétní příčina chyby se neukládá do této closure. |
| <a id="oura38-ex-11"></a>**OURA38-EX-11 — Neznámý a prefixed scope** | scope=extapi:DAILY a extapi:NewThing. | První je denní souhrny (spánek, readiness), druhý NewThing; lookup neznámému výsledku nevynutí lowercase. | Whitespace se netrimuje a překlad nepotvrzuje oprávnění. |
| <a id="oura38-ex-12"></a>**OURA38-EX-12 — Launch odmítnut** | Login URL se získá, launchUrl vrátí false. | Zobrazí browser warning, poll neprovede a mounted finally uvolní connecting. | Server mohl mezitím vydat state; false launch nevrací toto vydání zpět. |
| <a id="oura38-ex-13"></a>**OURA38-EX-13 — Začátek opětovného připojení** | Před voláním je uložená chybová connectNote. | Closure ji vymaže, warn=false a connecting=true; predOAuth nastavuje rodič zvlášť. | Nejde o získaný zámek nad metodou. |
| <a id="oura38-ex-14"></a>**OURA38-EX-14 — Text při launch=false** | Rodič vstoupí do větve otevreno=false. | Note řekne, že browser se nepodařilo otevřít, a warn=true. | Původní serverové připojení tím není automaticky odpojeno. |
| <a id="oura38-ex-15"></a>**OURA38-EX-15 — Ověřovací text po launch** | Launch Future se vrátí true, uživatel ještě OAuth nedokončil. | Closure ukáže Ověřuji připojení…, zatím bez tvrzení úspěchu. | True launch není provider autorizace ani signál jejího dokončení. |
| <a id="oura38-ex-16"></a>**OURA38-EX-16 — Poznámka po potvrzení** | confirmed=true, rodič je mounted a predOAuth už vymazal. | Closure nastaví note=null/warn=false; snackbar závisí na wasConnected v rodiči. | Při dřívějším connected může být potvrzení bez zeleného snackbar. |
| <a id="oura38-ex-17"></a>**OURA38-EX-17 — Nepotvrzení není definitivní chyba** | Poll vrátí false po ověřovacím okně. | Note doporučí dokončit Oura a obnovit stav, warn=true. | Pozdější serverový callback tím není vyloučen. |
| <a id="oura38-ex-18"></a>**OURA38-EX-18 — Výjimka po vnějším kroku** | Syntetická chyba E vznikne v try po vydání login URL. | Note obsahuje text E a warning; dřívější vnější krok se nevrací. | Do skutečného příkladu se nesmí vkládat živé OAuth URL/state nebo credential. |
| <a id="oura38-ex-19"></a>**OURA38-EX-19 — Finally jednoho pokusu** | První _connect končí, hypotetický druhý je ještě rozpracovaný. | První finally může nastavit connecting=false, protože flag není čítač. | Jde o mez přímého reentry metody, nikoli prokázaný průchod dvěma gesty. |
| <a id="oura38-ex-20"></a>**OURA38-EX-20 — Pomalá pravdivá probe** | První probe se hypoteticky vrátí true až po 20s, mounted zůstalo true. | PollUntil vyhodnotí ok před deadline a může vrátit true i po 15s. | Timeout není přerušení HTTP; žádné čekání20s ani request nebyly provedeny. |
| <a id="oura38-ex-21"></a>**OURA38-EX-21 — Stará connected hodnota po chybě** | load ponechal status.connected=true a současně nastavil unknown=true. | Probe vrátí false místo potvrzení starého statusu. | Jiné souběžné State změny nejsou tímto helperem seřazené. |
| <a id="oura38-ex-22"></a>**OURA38-EX-22 — Unmounted predicate** | mounted=false před dalším cyklem. | isActive vrátí false a helper nezačne další probe. | Nezruší už dříve odeslaný serverový požadavek. |
| <a id="oura38-ex-23"></a>**OURA38-EX-23 — Jednorázový refresh beze změny** | pred je connected=true, expiry A, needsReconnect=false, SpO2=true; nový stav má stejná pole. | Po GET zůstane nepotvrzená poznámka, protože chybí některá z výslovných změn. | Refresh sám neotevírá nový OAuth a neprovádí sync. |
| <a id="oura38-ex-24"></a>**OURA38-EX-24 — Začátek refresh** | connectNoteWarn=true před zavoláním refresh. | Úvodní closure nastaví ověřovací text a warn=false ještě před await GET. | Nezavádí samostatný refreshing flag. |
| <a id="oura38-ex-25"></a>**OURA38-EX-25 — Výsledek refresh false** | Zachycené potvrzeno=false. | Note vyzve dokončit přihlášení a zkusit obnovit znovu; warn=true. | Snapshot predOAuth tento callback sám nemaže. |
| <a id="oura38-ex-26"></a>**OURA38-EX-26 — Částečný výsledek s jednou chybovou kategorií** | status=partial, counts sleep 2/readiness2/HR30/SpO2=0; errors={heartrate:http_500}. | Uloží oranžovou částečnou poznámku s počty a českým tepovým popiskem, snackbar 8s a poté načte status. | Počty nejsou datum ani záruka nového měření; část kategorií mohla být serverem zpracovaná. |
| <a id="oura38-ex-27"></a>**OURA38-EX-27 — Sync flag před try** | Volání _sync na mounted State. | První closure nastaví syncing=true ještě před získáním klienta a POST. | Tento setState není krytý vnitřním try. |
| <a id="oura38-ex-28"></a>**OURA38-EX-28 — Jedna položka chyby** | e.key=daily_sleep, e.value=http_503. | Vrátí skóre spánku (http_503). | Jde jen o sestavení textu, bez překladu samotného error kódu. |
| <a id="oura38-ex-29"></a>**OURA38-EX-29 — Note přežije snackbar** | Zachycená note=Sync přeskočen, ok=true. | Uloží obě RAM hodnoty, takže text v běžné connected větvi může zůstat po 4s snackbaru. | Sbalení zničí State a tuto poznámku ztratí. |
| <a id="oura38-ex-30"></a>**OURA38-EX-30 — Catch po možném serverovém importu** | TriggerSync odpověď/parsing skončí hypotetickou výjimkou E. | Uloží Sync selhal:E a ok=false. | Text nepodporuje závěr, že server nic nezapsal. |
| <a id="oura38-ex-31"></a>**OURA38-EX-31 — Reset není finally** | Samotná catch Snackbar konstrukce/obsluha hypoteticky vyhodí chybu. | Kód za catch nemusí být dosažen a reset syncing nemusí proběhnout. | Tato mez nebyla runtime reprodukovaná. |
| <a id="oura38-ex-32"></a>**OURA38-EX-32 — Tiché selhání odpojení** | api.disconnect vyhodí chybu, předtím connected=true. | Catch chybu potlačí bez note/snackbar a connected zůstane true. | Reuse FIND-D3-04; klepnutí není potvrzení výmazu tokenu. |
| <a id="oura38-ex-33"></a>**OURA38-EX-33 — Odpojení ponechá status** | Před closure connected=true, status=S a note=N. | Změní jen connected=false; S a N zůstanou v RAM. | Pozdní jiné _loadStatus může connected znovu přepsat. |
| <a id="oura38-ex-34"></a>**OURA38-EX-34 — Mrtvá větev během connecting** | Build vybral needsReconnect=true a connecting=true. | Ukáže expired obsah bez syncu; obě zdejší tlačítka jsou disabled. | Jiná běžná větev má pro disconnect odlišná pravidla. |
| <a id="oura38-ex-35"></a>**OURA38-EX-35 — Unknown neznamená nové tlačítko** | statusUnknown=true, connectNote=null. | Varování se vytvoří, samo neobsahuje Obnovit stav. | Nový GET lze získat znovuvložením dítěte nebo jinou skutečnou akcí, ne neexistujícím prvkem. |
| <a id="oura38-ex-36"></a>**OURA38-EX-36 — Prázdná poznámka** | connectNote=null a connectNoteWarn=true. | Helper vrátí prázdný seznam i přes warn=true. | Příznak sám nestačí, aby tento builder zobrazil tlačítko. |
| <a id="oura38-ex-37"></a>**OURA38-EX-37 — Priorita nečitelného stavu** | loading=false, connected=true, status.needsReconnect=true a SpO2=false. | Vybere mrtvou větev před běžným upozorněním na chybějící SpO2. | Pokud je loading=true, má ještě přednost loading větev. |
| <a id="oura38-ex-38"></a>**OURA38-EX-38 — Textově jiná expirace stejného okamžiku** | pred expiry=2026-09-30T00:00:00Z; ted expiry=2026-09-30T02:00:00+02:00; oba connected=true/reconnect=false/SpO2=true. | Čistý helper vrátí true pro jiný nenull text, i když oba texty reprezentují tentýž okamžik. | Neprovádí DateTime parsing, kryptografické ověření nového tokenu ani volání serveru. |
| <a id="oura38-t01"></a>**OURA38-T01 — Pravdivostní hranice potvrzení T01** | pred=null; ted connected=false, reconnect=false | false — První guard odmítne disconnected. | Pouze ručně odvozená vstupní kombinace; funkce ani test nebyly spuštěné. |
| <a id="oura38-t02"></a>**OURA38-T02 — Pravdivostní hranice potvrzení T02** | pred=null; ted connected=true, reconnect=true | false — Druhý guard odmítne výslovné needsReconnect. | Pouze ručně odvozená vstupní kombinace; funkce ani test nebyly spuštěné. |
| <a id="oura38-t03"></a>**OURA38-T03 — Pravdivostní hranice potvrzení T03** | pred=null; ted connected=true, reconnect=null, expiry=null | true — Po guardech přijme absenci známého předchozího stavu; expiry rozdíl není vyžadován. | Pouze ručně odvozená vstupní kombinace; funkce ani test nebyly spuštěné. |
| <a id="oura38-t04"></a>**OURA38-T04 — Pravdivostní hranice potvrzení T04** | pred connected=false; ted connected=true, reconnect=false | true — Předchozí disconnected je early-true větev. | Pouze ručně odvozená vstupní kombinace; funkce ani test nebyly spuštěné. |
| <a id="oura38-t05"></a>**OURA38-T05 — Pravdivostní hranice potvrzení T05** | pred i ted connected=true/reconnect=false/SpO2=true, expiry stejná A | false — Žádná ze tří změn neplatí. | Pouze ručně odvozená vstupní kombinace; funkce ani test nebyly spuštěné. |
| <a id="oura38-t06"></a>**OURA38-T06 — Pravdivostní hranice potvrzení T06** | pred expiry=A; ted expiry=null; ostatní stejné connected=true/reconnect=false | false — Nový expiry musí být nenull; null rozdíl nestačí. | Pouze ručně odvozená vstupní kombinace; funkce ani test nebyly spuštěné. |
| <a id="oura38-t07"></a>**OURA38-T07 — Pravdivostní hranice potvrzení T07** | pred expiry=pozdější B; ted expiry=dřívější A; ostatní stejné connected=true/reconnect=false | true — Porovnává odlišný text, nikoli vzestup času. | Pouze ručně odvozená vstupní kombinace; funkce ani test nebyly spuštěné. |
| <a id="oura38-t08"></a>**OURA38-T08 — Pravdivostní hranice potvrzení T08** | pred connected=true/reconnect=true; ted connected=true/reconnect=null; expiry stejné | true — Ozilo testuje předchozí true, současný null není blokující true. | Pouze ručně odvozená vstupní kombinace; funkce ani test nebyly spuštěné. |
| <a id="oura38-t09"></a>**OURA38-T09 — Pravdivostní hranice potvrzení T09** | pred SpO2=false; ted SpO2=true; oba connected=true/reconnect=false; expiry stejné | true — Přesný false→true SpO2 přechod. | Pouze ručně odvozená vstupní kombinace; funkce ani test nebyly spuštěné. |
| <a id="oura38-t10"></a>**OURA38-T10 — Pravdivostní hranice potvrzení T10** | pred SpO2=null; ted SpO2=true; oba connected=true/reconnect=false; expiry stejné | false — Null není false a tato změna sama nestačí. | Pouze ručně odvozená vstupní kombinace; funkce ani test nebyly spuštěné. |
| <a id="oura38-t11"></a>**OURA38-T11 — Pravdivostní hranice potvrzení T11** | pred reconnect=true; ted reconnect=true a nová expiry; oba connected=true | false — Odmítnutí současného reconnect=true má před OR změn přednost. | Pouze ručně odvozená vstupní kombinace; funkce ani test nebyly spuštěné. |
| <a id="oura38-t12"></a>**OURA38-T12 — Pravdivostní hranice potvrzení T12** | pred expiry=null; ted expiry=A, connected=true/reconnect=false; pred také connected=true | true — Nenull nový text se liší od null předchozího. | Pouze ručně odvozená vstupní kombinace; funkce ani test nebyly spuštěné. |


## Doplňující neprovedené hrany životnosti a dat

Následující čtyři situace doplňují původních 50; všech 54 zůstává **NOT_EXECUTED**. Nejde o další spuštěné kontroly aplikace ani nové funkce.

| Příklad | Syntetické vstupy | Ručně odvozené očekávání | Mez |
|---|---|---|---|
| <a id="oura-peer-example-03"></a>**OURA-PEER-EXAMPLE-03 — Pozdní otevření po sbalení** | {"collapse": "během createLoginUrl await", "authorize_url": "https://example.invalid/oauth"} | Po návratu URL není před launchUrl mounted guard, takže řetězec může zahájit externí launch i po dispose. | Popsaná zdrojová možnost, nikoli provedené otevření nebo incident. |
| <a id="oura-peer-example-07"></a>**OURA-PEER-EXAMPLE-07 — Další probe za deadlinem** | {"false_probe_finished_s": 14.8, "interval_s": 1, "timeout_s": 15} | Po celém delay může další probe začít až v15.8s; timeout není kontrolovaný v hlavičce smyčky. | Počty a časy jsou syntetické, ne naměřený běh. |
| <a id="oura-peer-example-18"></a>**OURA-PEER-EXAMPLE-18 — Prázdný text expiry** | {"pred": {"connected": true, "expiresAt": "E1"}, "ted": {"connected": true, "expiresAt": ""}} | Prázdný String je nenull a různý, tedy může projít. | Fault/legacy DTO scénář; netvrdí se, že aktuální backend prázdnou expiraci vydává. |
| <a id="oura-peer-example-35"></a>**OURA-PEER-EXAMPLE-35 — Následný GET po zániku State** | State je odstraněný při čekání na sync POST, který se pak vrátí normálním výsledkem. | Zápis poznámky/snackbar se přeskočí, ale _loadStatus se ještě zavolá a může zahájit GET. Jeho vlastní UI při mounted=false nepřiřadí. | Ručně odvozená mez ze samostatně frozen sync kontraktu, nikoli provedený POST/GET nebo pozorovaný incident. |
