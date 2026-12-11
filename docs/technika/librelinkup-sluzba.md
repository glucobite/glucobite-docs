# LibreLinkUp: telefonní cloudová cesta a její hranice

Služba propojuje telefon s cloudem LibreLinkUp, zpracovává glykémii a volbu sledovaného člověka a předává body místní historii i alarmům. [Reference](../reference/mobile/librelinkup-sluzba.md) samostatně vysvětluje všechny vlastní definice. Přezkum je založený na čtení kódu; skutečné přihlášení, úložiště, databáze a serverové požadavky zde spuštěny nebyly.

Služba zajišťuje samostatnou telefonní LLU cestu vedle jiných CGM zdrojů. Tělo této třídy nemá automatické přepnutí závislé na nedostupnosti BLE. Její výstup do streamu, místní řádek s `pending`, pokus o alarm a připojení serverové zálohy jsou **různé výsledky**. Starý komentář o zpoždění cloudu 1–5 minut či verzí vyžadovaných dodavatelem není potvrzením současného vendor kontraktu. Oddělené pozadí a jeho pravidla mají již [vlastní popis](cgm-pristup-a-llu.md); tato karta jej neduplikuje.

## Skutečná registrace a callery

`injection.dart:356–378` vytvoří singleton s místním `GlucoseReadingDao`. Doplní provider e-mailu/hesla přes UserSettingsService, cleaner stejných secure údajů a `serverDio=apiClient.dio`. Jde o zdrojové vazby; žádné skutečné hodnoty nebyly čteny. Bez injektovaného Abbott Dio konstruktor použije `https://api-eu.libreview.io`, connect/receive timeout po 15 sekundách a pevné hlavičky s `version=4.16.0`, `product=llu.ios` a napodobením User-Agent. Předaný vlastní Dio dostane služba beze změn; defaultní konfiguraci mu nepřidá.

| Caller | Co skutečně používá |
| --- | --- |
| SettingsCubit a WizardCubit | Detailní `connectWithResult`, případný výběr člověka, ukládání secure údajů a po připojení historii. |
| Startup injection | Samostatný `login`, kontrolu, zda uložené údaje zůstaly stejné, `fetchConnections`, případně historii a timer. |
| DashboardBloc | Broadcast aktuálního bodu do události přehledu, `syncHistoryIfNeeded` při načtení a `fetchAndSaveHistory` při refresh. |
| SyncService | Doplnění mezery přes LLU za svých vlastních podmínek; nejde o přijetí bodů serverem. |
| Libre detail | Paměťová senzorová metadata a stav timeru, samostatný GET serverového patient status. Refresh detailu `_loadData` sám neznamená nový Abbott graph fetch. |
| AuthRepository | Stop pollerů při odhlašování; výmaz LLU údajů při skutečné změně user_id. Serverové spojení při tomto úklidu záměrně neodpojí. |
| DebugPage | Vlastní instanci bez DAO, oddělený login/volbu connection/timer/log stream; neprojde totožným Settings connect/server provisioning tokem. |
| DexcomShareService | Použije sdílené `activeCgmUserId` a `ForegroundCgmAlarm` z téže knihovny. |

Startup nepoužije slepě generaci účtu jako důvod zahození cloudového loginu: obnova session téhož účtu ji může také zvýšit. `cgm_start_po_prihlaseni.dart` rozlišuje stejné, jiné a zmizelé uložené údaje. Jiné znamenají nechat novější ruční připojení; zmizelé údaje spolu se změnou generace znamenají `zahodit`; jinak se pokračuje, protože null může být i chyba čtení. Po loginu i connections se toto caller rozhodnutí znovu vyhodnotí. `lluSpustitPollerPoStartu` pak dovolí timer při vybraném člověku **nebo** stavu missing; tím umožní pozdější kontrolu návratu uloženého člověka.

## Stav není měření úspěšnosti cloudu

| Hodnota | Přesný význam |
| --- | --- |
| `isLoggedIn` | `_authToken != null`, tedy true i pro prázdný token; bez kontroly expirace nebo platnosti u Abbottu. |
| `isConnected` | `_patientId != null`, tedy true i pro prázdné ID; nevyhodnocuje patientStatus, nový bod ani senzorovou živost. |
| `isPolling` | `_pollTimer != null`; neukazuje rozběhnuté Future a neodpovídá nutně `_pollingActive`. |
| `LluConnectResult.ok` | outcome je connected; serverError může současně existovat. |
| `lastServerPushError == null` | Žádná zaznamenaná chyba posledního pokusu; také serverDio chybělo a nic se neposlalo. |
| `sensorInfo` | Poslední přiřazená senzorová metadata; nejsou sama aktuálním SensorSession ani důkazem živého měření. |

Třída má oddělené `lastReading`, `lastError`, `sensorInfo`, seznam lidí a jejich stav. Některé chybové větve starý stav ponechají. Například neplatný nový measurement starý lastReading nemaže; úspěšný current parse sám nemusí smazat dřívější lastError. Odpověď bez sensor mapy starý sensorInfo nepřepíše. Místní enum patientStatus a serverový String patient_status jsou různé údaje.

## Generace účtu a epocha explicitní relace

`AccountScope.currentGeneration` je statická generace v jednom isolate, měněná přihlášením, odhlášením či některými změnami aktivního účtu/session. Není to porovnání user_id a background isolate má vlastní čítač. `EpochaRelaceCgm` je naproti tomu čítač jedné instance LLU služby. Nový explicitní connect a logout ji zvýší; `stopPolling` nikoli. Novější explicitní akce může předběhnout starší i uvnitř stejného účtu.

Tyto ochrany působí na **konkrétních místech**. Přihlášení a seznam lidí kontrolují epochu a někdy volitelnou účetní generaci. Aktuální parser zná jen předanou optional generaci; history zachytí účetní generaci. Poller k ní přidá `_pollingActive`. Nejde o plošné zrušení requestu, transakci, rollback nebo garanci nulových vedlejších účinků po předběhnutí.

`AccountSession.hasActiveSession` se ptá na přítomnost GlucoBite access tokenu. Neověřuje jeho expiraci ani autorizaci u serveru; nezaregistrované AuthStorage a zachycená neočekávaná výjimka vracejí true. Tuto neurčitou větev doplňují generační a polling guardy calleru. Samostatný `activeCgmUserId` vezme explicitní scope, potom DI scope a jinak fallback 1; není to potvrzení aktivní session.

U opt-in serverového connect POST nese Options zachycenou generaci. Skutečný AuthInterceptor ji ověří po načtení tokenu a znovu před retry po 401. Ostatní serverové status/DELETE helpery v této třídě takovou explicitní vazbu nepřidávají. Dokumentace z toho nevyvozuje pozorovaný incident mezi účty.

## Login a regiony

`login` je bool wrapper nad `prihlasit`: pouze ok dává true, selhalo i zahozeno false. `prihlasit` zachytí epochu před prvním await, loguje maskovaný e-mail a jména hlaviček a pošle JSON na `/llu/auth/login`. Po odpovědi má epoch a optional generation bránu. Redirect s regionem přepíše baseURL na `https://api-$region.libreview.io` a rekurzivně zopakuje stejný pokus se stejnou epochou. Není tu explicitní limit počtu takových přesměrování. `region` z argumentu connect je samostatně určený **serverový payload**, ne předběžné nastavení této login URL.

Ticket musí obsahovat nenull token; prázdný String se neodmítne a expirační údaje ticketu se nepoužijí. Z nenulového a neprázdného userId se počítá SHA256 nad UTF8 pro hlavičku account-id. Login-id je dodaný e-mail, authorization je Bearer token. Chybějící userId starý `_accountId` sám nevyčistí, takže nejde o všeobecný reset předešlých hlaviček.

Následuje best-effort mirror do preferences: token, případně account-id a region host, z lokálních kopií právě přijatých údajů. Kontroly před těmito jednotlivými kroky nezruší již zahájený zápis; poslední mirror await nemusí následovat další epoch check. Před mirror await už také mohlo dojít ke změně paměťových auth polí. Chyba mirroru se vypíše a může stále vrátit ok; bool úspěch jednotlivých preference zápisů se nekontroluje. Žádný blanket příslib „po každém await bez účinků“ se proto z komentáře nepřebírá.

Dio chyba při stále platné epoše nastaví lastError na HTTP kód nebo síťový text. Callback `priVypadkuSite` se volá jen pro typy connectionError/connectionTimeout. Je to konkrétní programová klasifikace; není zde nezávislý důkaz, že dodavatel nemohl pokus vidět nebo započítat. Log/callback výjimka může ležet mimo místní zachycení. Zahozený login nechá auth pole beze dalšího úklidu, ale přidá diagnostický řádek; neodvolá své starší účinky.

## Výběr člověka a potvrzení

`fetchConnections` zavolá `/llu/connections`. Pro výběr bere všechny záznamy typu Map<String,dynamic>, zatímco viditelné patientOptions vytváří jen pro mapy s neprázdným ID. **Nejsou to vždy totožné množiny.** Čistý `pickLluConnection` má pořadí:

1. Prázdný seznam → noConnections.
2. Neprázdné explicitní ID → přesná shoda, jinak notFound.
3. Neprázdné uložené ID → přesná shoda kdekoliv v seznamu, jinak missing.
4. Bez obou voleb jedna mapa → ok; více map → selectionRequired.

ID netrimuje a převádí na String. Při duplicitním ID najde první záznam. Jedinou mapu automaticky přijme i bez použitelného patientId, takže samotný bool true této metody není obecný validátor odpovědi. `patientOptions` zachovává pořadí dodaných vhodných map. Factory jméno trimuje a složí displayName, iniciály používají první Dart String znak. Serverová factory přijímá jen patient_id/iniciály; v aktuálním produkčním hledání její přímý caller nebyl nalezen.

SelectionRequired a missing nastaví místní `_patientId` na null. NotFound a noConnections jej výslovně nemažou. Missing ponechá uložený výběr a pokusí se zapsat `llu_patient_missing=true`; pokud se stejný člověk vrátí, úspěšná větev tento příznak odstraní. Selhání preference operace není potvrzený zápis. Zvolený člověk se zrcadlí pro pozadí; explicitní argument nebo jediný connection potvrdí ID v `llu_patient_confirmed_id`. U více lidí s dosud nepotvrzeným uloženým ID mohou data pokračovat od něj a UI má nabídnout potvrzení.

Při explicitním připojování se `useStoredChoice=false`: rozhoduje se znovu. Settings/Wizard během potřebné volby drží e-mail a heslo v paměti a předčasně je neperzistují svými secure settery. **To neznamená, že celá služba před volbou nic nezapsala:** předchozí login už mohl změnit token, hlavičky a jejich preference zrcadla. `_pripojit` předem nezastavuje starý timer. Větev čekající na volbu tedy nevolá nový startPolling/server push, ale nemusí tím zastavit již běžící poller.

Skutečný dialog má volby po řádcích, žádný předvýběr, tlačítko Sledovat aktivní po volbě a Zrušit; kliknutí mimo je zakázané. `LluConnectResult.needsPatientChoice` platí jen pro selectionRequired/patientNotFound. Výsledek serverového pushe s chybovým kódem tyto místní výběrové outcome automaticky nevytvoří. Případný `LLU_MULTIPLE_PATIENTS` či `LLU_PATIENT_NOT_FOUND` se rozpoznává podle error pole, ne samotného 409/422.

## Aktuální bod a místní historie

`fetchCurrentGlucose` po login/patient gate obnoví canonical timezone a zavolá `/llu/connections/$_patientId/graph`. Čte jen connection.glucoseMeasurement a předá optional generation do parseru. Nezachytí samostatnou LLU session epochu. Při 401 vynuluje token a nastaví Token expired; tato chybová větev sama nemá epoch/generation bránu. Neúspěšné nebo chybějící měření dá null, nikoli náhradní starou hodnotu.

Společný `LibreLinkUpGlucoseParser` vyžaduje číselný celočíselný GlucoseUnits. Pro 0 stále vyžaduje číselné Value, ale je-li navíc ValueInMgPerDl číselné a konečné, odvodí mmol/l přednostně z něj dělením sdíleným faktorem 18,0; jinak použije Value a raw mg/dL dopočítá násobením. Pro 1 vyžaduje ValueInMgPerDl a dělí stejným faktorem. Řetězec se nepřevádí na číslo: v povinném `Value` nebo v `ValueInMgPerDl` u jednotky 1 může vést k typové chybě; nepovinné `ValueInMgPerDl` u jednotky 0 se jako nečíselné ignoruje a parser použije `Value`. Ověřuje konečnost obou odvozených hodnot a aplikační mez 0.5–40 mmol/l. To je **programová validační hranice**, nikoli doporučené zdravotní pásmo. Tato služba přidá povinný String Timestamp a odmítne null, chybný nebo striktně budoucí čas. Spodní maximum stáří zde není. API TrendArrow se mění na logovou šipku; alarmový trend se z této šipky nepočítá.

`LibreAbbottTimestamp` zpracuje ISO s offsetem jako absolutní okamžik; naivní ISO či Abbott wall-clock interpretuje podle předané IANA zóny, jinak podle zóny zařízení. `_refreshCanonicalTz` čte její preference jméno. Prázdné/missing nastaví null, **chyba čtení zachová předchozí hodnotu**, ne vždy null. Login ani logout zde canonicalTZ automaticky nemažou. Interní podrobnosti parseru mají vlastní významové karty; tento modul jim jen předává kontext.

Po úspěšném parseru a optional generační kontrole se **nejprve** přiřadí lastReading a přidá glucoseStream. Teprve pollovací caller později zkontroluje oprávnění lokálního zápisu. Událost do přehledu tak není potvrzením insertu, serverového přenosu nebo alarmu. Broadcast neposílá pozdějšímu subscriberu automaticky lastReading. Stop timeru stream nezavírá a sám nepředá parseru zákaz publikace; konkrétní ochranu účtu poskytne jen dodaná generation.

`fetchAndSaveHistory` má vlastní vstupní gate token/ID/DAO a AccountSession, potom zachytí účetní generaci. Z jedné graph odpovědi nejprve parsuje current a může jej publikovat. Až poté zkoumá graphData. Null/prázdný seznam nebo nečíselné envelope GlucoseUnits vrátí 0 **dříve, než uloží i tento platný current**. Jednotlivé graph položky s vlastními jednotkami tuto povinnou obálkovou kontrolu neobcházejí.

Historické Map položky zůstávají v API pořadí, bez zdejšího řazení, stránkování nebo pevné dolní časové hranice. Chybné/null/budoucí timestampy se přeskočí. Před insertem se čeká na `existsByTimestamp` a kontroluje účetní generace. Jednotky položky se použijí vlastní, pokud nejsou null, jinak envelope. Insert má:

| Pole | Zdrojová hodnota |
| --- | --- |
| `localUuid` | `libre_api_${timestamp.millisecondsSinceEpoch ~/ 1000}` |
| `userId` | synchronní aktivní CGM userID helper |
| `source` | `libre_api` |
| `syncStatus` | `pending` |
| `timestamp` a `value` | stejný platný bod, žádná fallback hodnota z minulého lastReading |
| `createdAtLocal`, `updatedAtLocal` | skutečný místní čas sestavení insertu |

`existsByTimestamp` v tomto DAO **nefiltruje source, user_id ani isDeleted**. Může tedy vynechat LLU insert při stejném razítku jiného zdroje nebo smazaného řádku; účetní izolace není vlastností tohoto dotazu. Jedinečnost localUuid je další, odlišná ochrana a identita používá celé epoch sekundy, nikoli libovolnou přesnost timestampu. Každý insert má vlastní catch; text „dup?“ neprokazuje, že každá zachycená DB chyba byla skutečně duplicita.

Po grafu se stejným postupem může uložit právě parsovaný current. Žádný bod se nevytváří z nového času a staré lastReading.value. Chyba vnějšího try však může po několika úspěšných insertech vrátit **0 bez rollbacku**. Naopak generační odchod uprostřed vrací dosavadní saved. Počet je tedy zdrojový výsledek tohoto průchodu, nikoli potvrzený počet nových serverových řádků. Místní pending frontu přenáší samostatný SyncService.

`syncHistoryIfNeeded` kontroluje nejnovější nondeleted místní bod **jakéhokoli zdroje**. Prázdnou DB bere jako now−24h; pokud je čas striktně před now−15min a LLU je přihlášeno/připojeno, spustí historii. Čerstvý jiný CGM zdroj může tento fetch vynechat. SyncService má odlišný gap caller: prázdnou DB přeskočí a požaduje `gap.inMinutes > 15`, tedy až alespoň 16 celých minut. Tyto podmínky se neslučují do jedné údajně přesné hranice.

Komentáře o přibližné délce vendor graph historie, dostupnosti jiných endpointů nebo zaručeném zacelení mezer nejsou nově ověřené platformové vlastnosti. Z těla plyne jediný graph request a zpracování toho, co právě vrátí.

## Poller, relogin a alarmový adaptér

`startPolling` nastaví `_pollingActive=true` před okamžitým `_pollAndSave` a založí timer 60 sekund. Existující timer další nezaloží. Future okamžitého i periodického volání se neawaituje; **single-flight chybí**, takže při delší práci se cykly mohou překrývat. `debugPollOnce` povolí stejný flag a vrátí awaitovatelný cyklus bez timeru; samo jej po dokončení nevypne. Označení visibleForTesting z metody nedělá čistou funkci a při tomto přezkumu se nespouštěla.

Poller zachytí AccountScope generaci před await a pomocníkem `porad` později ověřuje aktivní flag a stejnou generaci. Bez tokenu zkusí auto relogin. Bez člověka nejvýše po pěti minutách znovu načte connections; při missing tím může znovu najít právě uložené ID, nehádá jiné. Před aktuálním fetch zachytí předchozí lastReading pro vlastní trendovou řadu. Pokud fetch skončí 401 a token se stane null, zkusí jeden relogin a opakovaný fetch.

Auto relogin bez provideru nebo při `_pripojeniBezi>0` skončí ještě před změnou cooldownu. Jinak nejprve zkontroluje, zda od posledního pokusu uplynulo alespoň 10 minut; pokud ne, skončí bez změny razítka. Povolený pokus označí nynějším wall-clock časem. Null provider výsledek, obecná výjimka nebo běžné odmítnutí loginu tuto lhůtu spotřebují. Předběhnutá epocha nebo uvedená connectionError/connectionTimeout klasifikace dovolí obnovit předchozí razítko, pokud je pole pořád rovné tomuto pokusu. Jiné časové chyby a 429 automaticky neodpouští. Posun hodin zpět může odklad prodloužit. Není to serverem potvrzený rate-limit reset.

Po stažení je před DB/alarmovou částí potřeba nenull reading a DAO. Teprve pak `porad` a AccountSession gate, source-agnostic existence dotaz a další `porad` před novým insertem. **Existující bod ani spolknutá insert chyba samy alarmovou část nevyloučí.** Vyhodnocení je oddělené od novosti DB řádku. Některé chyby mimo jednotlivé catches, například existence dotazu, mohou opustit celou poll Future.

`ForegroundCgmAlarm.evaluate` zkusí read-only DAO kandidáty: default lookback 45 minut, nejvýše 200 řádků newest-first a isDeleted=false. Odděleně načte prioritu. Chyba DAO dá prázdnou DB sadu, chyba preference default latest. `decide` vloží právě stažený bod první, potom paměťové a DB body. Použije existující `CgmSourceSelector.selectForAlarm`; nevytváří druhý vlastní selector.

Při konkrétní prioritě má význam její čerstvost/fallback; při latest a alespoň dvou čerstvých známých zdrojích mohou podle existujícího pravidla alarmovat oba. `selection.drivesAlarm` při neznámém sourceId používá fail-open true. Samotné drives=true tedy není plošné potvrzení známého a čerstvého senzoru. `seriesFor(pollerSourceId)` v režimu více zdrojů dodá řadu právě tohoto polleru, nikoli automaticky zdroje v hlavním labelu.

`trendFromSeries` předpokládá newest-first vstup. Najde první timestamp <= reading anchor, vezme nejvýše **40 bodů**, při méně než dvou vrátí null a jinak deleguje na [existující alarmový trend](../medicina/cgm-rychlost.md). Sám netřídí, neodstraňuje duplicity a nevyjadřuje 40minutové okno. Dva body nemusí zaručit nenull výsledek; společná funkce má vlastní podmínky a fallback. Injektovaný now do evaluate také nemění skutečný wall-clock cutoff DAO dotazu.

Po await evaluate poller znovu ověří `porad`; při drives=false skončí, jinak volá alarmSink s hodnotou, trendem, časem a `sourceId=libre_linkup`. Zachycená chyba této části se polyká. Volání alarmSink znamená **pokus o vyhodnocení**, ne důkaz skutečného doručení notifikace. Tentýž adaptér používá i Dexcom se svou vlastní vstupní řadou.

## Připojení serveru a odpojení

`connectWithResult` drží čítač explicitních připojení v try/finally, ne mutex dvou ručních akcí. `_pripojit` spustí novou epochu, login, rozhodnutí o člověku, start timeru a **až potom awaituje** serverový credential POST. Zápis secure e-mailu/hesla provádějí Settings/Wizard callery; při potřebě volby se odloží, při některých běžných chybách se uloží pro další start. Opožděné připojení může vrátit accountChanged i pro novější akci stejného účtu. Po server POST se starý výsledek zahodí, tím se ale neodvolá request nebo dřívější mirror zápis.

| Serverová operace | Přesná cesta a vstup | Výsledek helperu |
| --- | --- | --- |
| POST | `/api/v1/libre/connect`; email, password, region; patient_id jen neprázdné | void, případný lastServerPushError; success body se nerozebírá |
| DELETE | `/api/v1/libre/disconnect`; bez vlastního captured generation Options | bool; true také při chybějícím serverDio |
| GET | `/api/v1/libre/status`; bez vlastního captured generation Options | String patient_status nebo null; lokální enum nemění |

Serverové cesty jsou aktuální konstanty `ApiConstants` ř. 62–64, bez koncového lomítka. Nejsou to Abbott `/llu` endpointy. Vstupy jsou jména statických polí, nikoli skutečné přihlašovací údaje.

Server push může být přeskočen, odmítnut nebo úspěšně dokončen; telefonní connected/ok tím nespadne. Helper úspěšné response body neanalyzuje. Log „24/7 záloha aktivní“ není měření budoucího sběru. Kódy chyby bere z `error` nebo `detail.error`, případně z JSON stringu; jejich seznam lidí nepřevede sám do místních patientOptions. Backend má vlastní host/patient validační patterny, autentizovaný user_id a případný souhlasový gate; jejich aktuální vynucení se neodvozuje z historického komentáře routeru.

| Akce | Paměť/timer | Preference a secure údaje | Server |
| --- | --- | --- | --- |
| `stopPolling` | flag false, timer cancel/null; epochu nemění | Beze změny | Žádný disconnect |
| `logout` služby | Nová epocha, stop, auth/patient/lastReading/lastError a tři auth hlavičky se vyčistí | Mirror/secure beze změny | Žádný disconnect |
| `clearCredentials` | Logout | Mirror úklid a optional secure cleaner | Záměrně neodpojí |
| `disconnect` | Logout | Mirror úklid; secure údaje maže caller SettingsCubit | Zkusí DELETE, vrátí bool |
| `retryServerDisconnect` | Sám další lokální úklid neprovede | Beze změny | Zopakuje pouze DELETE |
| `dispose` | Stop a zahájení close obou streamů | Mirror/secure beze změny | Žádný disconnect |

Konkrétní tokenový a regionový mirror používá klíče `bg_llu_auth_token` a `bg_llu_region`; jde o názvy ve zdroji, nikoli čtení jejich skutečných hodnot.

Logout služby **nečistí všechna pole**: ponechá sensorInfo, patientOptions/status/confirmation, canonicalTZ, baseURL, cooldowny, logHistory a lastServerPushError. `_clearLocalMirror` zvlášť vynuluje tři výběrové stavy a sériově odstraní šest klíčů: token, region, patient ID, account ID, confirmed patient ID a missing flag. Jedna výjimka přeskočí pozdější removals; false bool se nekontrolují. Není to transakce ani úklid chráněný captured epochou/generací.

Server DELETE bez serverDio vrátí true jako „není co volat“, nikoli pozorované odpojení. Po chybě se nabízí samostatná UI akce Zkusit znovu. GET server status vrátí pouze String patient_status nebo null, slučující neověřený stav/chybu/nedostupnost. Místní patientStatus tím nepřepíše. Žádná z těchto akcí automaticky neruší všechny již zahájené Future.

`dispose` neawaituje controller.close futures a nerotuje epochu. Pozdní `_log` či stream.add může po uzavření vyhodit; `_log` přitom stihl append do neomezeného veřejného logHistory před add. Maskování e-mailu chrání konkrétní login text a popisek účtu v UI. Obecné `_log` samo obsah nesanitizuje; jména, ID, serial nebo response body mají jiné log callery. Dokumentace popisuje zdrojový efekt, skutečné logy nebo osobní údaje nečetla.

## Senzorová metadata

`LluSensorInfo` uchová raw `w` jako diagnostické lifetimeDays. Pro expiraci jej ignoruje: pt=3 mapuje na libre2plus, pt=4 a neznámý na libre3. Délku převezme ze společného katalogu, aktuálně 15/14 dnů. Přičte Duration v násobcích 24 hodin k aktivaci a remaining ořízne na nulu. Je to aplikační fallback a odhad, nikoli potvrzení délky skutečného měření. Ručně vedená senzorová relace a její historie mají [samostatný uživatelský průchod](../uzivatel/zivotnost-senzoru.md).

<a id="calc-llu-patient-choice"></a>
## Pravidlo výběru sledovaného člověka

**CALC-LLU-PATIENT-CHOICE.** Jde o vlastní softwarové rozhodování, které vybírá mapu z odpovědi LLU. Neověřuje fyzickou totožnost člověka. Výstup tvoří stav a volitelná vybraná mapa; počet lidí s použitelným řádkem v dialogu může být jiný než počet map, nad nimiž rozhoduje picker.

Vstup je uspořádaný seznam map `connections`, volitelné výslovně zvolené ID a volitelné uložené ID. Pravidlo postupuje přesně v tomto pořadí:

1. Prázdný seznam vrátí `noConnections`, i kdyby bylo předáno ID.
2. Neprázdné výslovné ID se hledá přesně v celém seznamu. První shoda vrátí `ok` s mapou, nenalezení `notFound`. Uložené ID tuto neúspěšnou volbu nenahrazuje.
3. Bez použitelné výslovné volby se stejně hledá neprázdné uložené ID. Nenalezení dá `missing`; jiný jediný člověk se automaticky nepřevezme.
4. Bez obou voleb se jediná mapa přijme jako `ok`; více map dá `selectionRequired`.

Při hledání se `patientId` převádí na String a porovnává beze změny velikosti písmen a bez trimování. Prázdné argumentové ID se ignoruje. Duplicitní ID rozhodne první mapa. Větev jediné mapy sama nekontroluje přítomnost použitelného ID; `{}` proto může projít tímto čistým helperem. Viditelné `patientOptions` následně filtrují neprázdné ID. Není přípustné zaměnit návrat `ok` pickeru za úplnou validaci vendor odpovědi.

| Ručně odvozený vstup | Výstup pickeru |
|---|---|
| Žádné mapy, explicitně B | `noConnections` |
| Mapy A,B; uloženo B | `ok`, druhá mapa |
| Jediná A; explicitně C a uloženo A | `notFound` |
| Jediná A; uloženo B | `missing` |
| A,B; explicitní ID prázdné | `selectionRequired` |
| Jediná prázdná mapa; žádná volba | `ok`, tato mapa |
| Dvě mapy s ID A; explicitně A | `ok`, první mapa |

Tabulka je odvozená čtením zdroje a nebyla zde vykonána jako test. Caller `fetchConnections` samostatně mění patient stav, zrcadlí volbu a rozlišuje potvrzení. Při explicitním připojování nepoužije starou uloženou volbu. Login přitom mohl již změnit auth stav a jeho zrcadla před otevřením dialogu.

Startup helper má další jednoduché pravidlo: poller dovolí, když `maSpojeni || stav == missing`. Proto samotné `true` neověřuje konzistenci všech stavů. Při `missing` umožní později zkusit návrat právě uloženého člověka. Settings/Wizard, vlastní volba, začátek polleru a serverový POST mají své další brány popsané výše.

## Vazba na stávající výpočtová pravidla

Telefonní obnova přihlášení je samostatná varianta [pravidla LLU obnovy](cgm-pristup-a-llu.md#llu-obnova): má rekurzivní regionový login bez vlastního limitu přesměrování, instanční epochu a automatický desetiminutový odklad. Výslovná a automatická cesta přidávají jiné brány; nelze jim přisoudit limit dvou pokusů z implementace pozadí.

Příjem aktuálního bodu, historie a polleru doplňuje [stávající orchestraci grafu](cgm-synchronizace-celek.md#llu-graph). V této variantě je publikace streamu oddělená od místního `pending` řádku a od serverového potvrzení. Dřívější izolované důkazy cesty pozadí nejsou vykonáním této telefonní služby.

Alarmový adaptér používá [společný trend a jeho pojistku](../medicina/cgm-rychlost.md#alarmova-pojistka). Přidává pouze výběr řady a omezení na nejvýše 40 bodů, nikoli nový trendový vzorec. Řetězec nemá obecnou záruku konečnosti libovolného vráceného trendu a nepředstavuje klinické ověření.
