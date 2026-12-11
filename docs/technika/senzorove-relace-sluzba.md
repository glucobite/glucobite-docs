# Mobilní evidence senzorových relací

Zdrojově ověřený popis z 24. 10. 2026 pokrývá celý `sensor_session_service.dart`: 1 257 řádků, 73 individuálních definic a 15 callback rolí. [Přesná reference](../reference/mobile/senzorove-relace-sluzba.md) zachovává původní raw ID. [Serverový kontrakt](senzorove-relace-zivotnost.md), [připomínky](pripominky-zivotni-cyklus.md) a [uživatelská cesta](../uzivatel/senzory.md) zůstávají samostatnými kontexty. Žádná aplikace, preference, HTTP, databáze, notifikace ani zařízení se zde nespouštěly.

Současný kód repozitáře od commitu `1d4fc0e2` (31. 10. 2026) navíc váže místní seznam na účet ([přepnutí účtu](#prepnuti-uctu-n3)) a ukládá časy jako okamžik ([uložený čas](#ulozeny-cas-n21)). Vydané APK 1.41.0+55 tyto změny neobsahuje; commit `1d4fc0e2` je předkem vydaného APK 1.42.0+56 (u majitele nainstalovaného 1. 11. 2026) i APK 1.46.2+62, nainstalované u majitele 17. 11. 2026 ([evidence vydání](../zmeny/vydani.md#run5-nenasazeno)).

## Co služba skutečně spravuje

`SensorSession` je evidovaný start, očekávaná délka a případný ručně zapsaný konec s identitou UUID vytvořenou mobilem. Sama evidence nedokazuje fyzické nasazení, čerstvou glykémii ani skutečný konec výrobku. `source='auto_llu'` vzniká až při potvrzení návrhu v UI; přímý datový konstruktor tento původ neověřuje.

`injection.dart:700–712` registruje singleton s `SensorSessionsApiClient` a `AccountScope`. Konstruktor nic nenačítá. Bez API jsou síťové větve nečinné, místní evidence může fungovat dál. Každá instance má vlastní frontu, throttle a příznaky; statická `revision` je společná pouze uvnitř isolate.

Služba sama nemění zásoby, nepřidává plán notifikace, neposílá glukózový alarm a nenaviguje. `supplyDeducted` je jen uložený příznak. Skutečný odečet zásoby má vlastní UI potvrzení a serverový request.

## Místní seznam, čtení a historie

Globální JSON klíč je `sensor_sessions_v1`, samostatný owner klíč `sensor_sessions_owner_user_id`. Řádky samy nemají user ID. `getAll` provede getInstance, reload a decode. Bez platného seznamu i při výjimce vrací prázdno, nikoli chybový stav. Čtení nevolá owner guard `_ownsLocalSessions`; v současném kódu repozitáře ale před decode volá pojistku `_zahodCiziSeznam`, která seznam jiného účtu zahodí ([přepnutí účtu](#prepnuti-uctu-n3)). Vydané APK 1.41.0+55 vlastníka při čtení nekontroluje.

`decodeList` přeskočí nonMap položky a řádky, jejichž `fromJson` vrátí null. Neplatný dynamic cast, neřetězcový mapový klíč či nezpracovatelná číselná konverze ale může vyvolat outer catch a vrátit prázdno za celý seznam, i když dříve obsahoval validní řádky. Nejde tedy o úplnou per-item toleranci. Pořadí je startedAt sestupně, bez sekundárního id při shodě času.

`getActive` znamená pouze `endedAt==null`. Relace po očekávaném konci se tím sama neukončí. `getCurrent` vrátí z aktivních jen nejnovější. `activeForFamily` nejprve projde všechny aktivní pro přesnou rodinu a teprve potom vezme první neurčenou/neznámou rodinu jako legacy fallback. Argument rodiny sama nenormalizuje.

`_save` seřadí kopii, zapíše JSON, pokusí se zapsat owner a zvýší revision. Bool výsledky preference setterů se nevyhodnocují; úspěšný Future ani revision nejsou dokladem trvalého OS uložení. `_setOwner` chybu pouze loguje. Seznam a owner nejsou jedna transakce.

Limit 20 není tvrdý počet všech relací. Při ořezu se zachovají všechny aktivní a zbývající kapacitu vyplní nejnovější ukončená historie. Je-li aktivních 21, všech 21 zůstane. Odříznutí místní historie nevytváří serverový DELETE; serverový GET má vlastní výchozí limit 20.

## Přidání, výměna a úprava

| Operace | Skutečný místní účinek | Co dokončení nepotvrzuje |
|---|---|---|
| `addSensor` | Nové UUID, ostatní aktivní relace zůstávají. | Síťové přijetí, odečet skladu nebo naplánování. |
| `replaceSensor` s id | Ukončí jen shodné aktivní id a založí nové. | Automatickou shodu rodiny; rozhodující je předané id. |
| `replaceSensor` bez id | Ukončí všechny aktivní relace. | Že UI záměrně vybralo jednu konkrétní rodinu. |
| `updateSession` | Upraví první shodné id, nenalezené vrací null. | Že skladová operace proběhla či server záznam přijal. |

Společné `_start` ukončí starou relaci nejdříve v jejím vlastním startu: `max(old.startedAt,new.startedAt)`. Novou délku clampuje na 1–30 a source ponechá jen pro přesný `auto_llu`, jinak `manual`. Typ a sérium zde nenormalizuje ani nekontroluje katalog; datum může být minulost i budoucnost. Přímý konstruktor modelu neprovádí ani clamp.

Po místním `_save` následuje `unawaited(push(force:true))`. UI může dostat nový model dříve, než se PUT dokončí. `copyWith` používá `??`: null znamená zachovat, takže takto nelze vynulovat typ, sérium ani endedAt; false pro supplyDeducted naopak funguje. Update nemá validaci endedAt>=startedAt.

Místní read-modify-write operace nejsou součástí síťové fronty a nemají CAS. Dvě souběžné změny mohou vycházet ze stejného seznamu a pozdější zápis přepsat druhou. Revision listener vyvolá nové načtení UI, není databázovým streamem ani časovačem, který by sám přepočítával odpočet každou minutu.

## PUT a DELETE: co skutečně serializuje fronta

`_serialne` připojí práci na konec `_retez`. Volající dostane původní Future s hodnotou nebo chybou. Nový queue tail má prázdný success/error handler, proto chyba jedné práce nezablokuje další. Tři callback role mají oddělený význam: spuštění, úspěšný konec a zotavení tailu.

`push` bez API vrátí. Již běžící nebo zařazený push způsobí jen zařazení flush DELETE a návrat, nikoli další PUT nového místního snapshotu. Jinak se busy nastaví před zařazením a uvolní ve finally.

Vnitřní tělo vždy nejprve zkusí čekající DELETE, a to i při prázdném seznamu nebo throttlu. Potom bez force přeskočí PUT, je-li od posledního úspěchu méně než pět minut. Forced push tuto časovou podmínku obchází, nikoli busy větev. `lastPush` je pouze instanční paměť a používá DateTime.now; posun hodin může měnit délku throttlu.

Neprázdný snapshot před PUT projde owner kontrolou. PUT odešle osm wire polí v UTC. Klient vrací seznam response map, ale služba jej nepoužije k přepsání lokálu ani k porovnání revizí. NeList response se v klientovi změní na [], takže i tak může být dokončení považováno za úspěch. Chyba parsování může naopak nastat po serverovém commitu; chybový výsledek sám neprokazuje absenci zápisu.

Po dobu PUT se smazaná id sbírají do `_smazanoBehemPut`. Po úspěchu se průnik s odeslanými id při nezměněné generaci a propustném ownerovi znovu tombstonuje a odešle DELETE. Generation guard chrání tuto dodatečnou větev, není univerzálním zrušením requestu ani celého toku. Při neúspěšném PUT se tato post-PUT oprava neprovede. Fronta platí jen pro tuto instanci/isolate; server nemá tímto zajištěné verzování více zařízení. Zachovat původní [serverovou mez opětovného oživení](senzorove-relace-zivotnost.md).

## Čekající smazání a hranice účtů

`deleteSession` a `knownFamilies` nemají v aktuálním vlastním `mobile/lib` nalezený aktivní caller mimo deklaraci. Mazání je dostupná veřejná metoda; nelze jej vydávat za doložené současné tlačítko ve správě senzoru. Následující popis je podmíněné chování metody při zavolání.

Je-li id v místním seznamu a existuje API s propustným ownerem, před `_save(rest)` se zkusí přidat tombstone. Následuje místní zápis a flush spuštěný bez await. Nenalezené id je no-op; nevytvoří se tombstone ani revision. Vlastní služba neruší scheduler.

Tombstones mají klíč `sensor_sessions_tombstones_v1_<userId>`, při neznámém účtu suffix `nezname`. Suffix se načítá znovu při každém čtení/zápisu; není zachycen na celou flush operaci. `_addTombstone` chybu loguje a tlumí, preference bool se nekontroluje. Komentář o trvalém předzápisu je tedy záměr, nikoli neomezená garance každého selhání úložiště.

Flush postupně provede DELETE. Úspěšné dokončení a Dio 404 považuje za hotovo, jiné chyby nechá čekat. Před odebráním potvrzených id znovu načte sadu, aby nepřepsal snadno nová smazání. Potvrzený počet nastaví až po zápisu zbytku: pokud zápis vyhodí, vrátí 0 i po serverových DELETE. Nejde o atomický read-modify-write ani o transakci napříč změnou účtu.

`_ownsLocalSessions` bez scope, bez známého current id nebo při chybě vrací true. Jde o fail-open kontrolu. Chybějící owner zkusí osvojit aktuálnímu id. Nevolá reload. `_save` může owner později samostatně přepsat. Běžné čtení a pull touto podmínkou neprocházejí; v současném kódu repozitáře je chrání pojistka čtení popsaná níže. Z toho neplyne pozorovaný únik dat; je to přesný rozsah zdrojového guardu bez přístupu ke skutečnému účtu.

<a id="prepnuti-uctu-n3"></a>
## Přepnutí účtu: úklid a pojistka čtení

Tato část popisuje kód od změny RUN5-NAL N3 (`1d4fc0e2`), tedy poprvé vydané APK 1.42.0+56, dále vydané APK 1.43.0+57 a 1.44.0+58, vydaná APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i současný kód repozitáře, nikoli vydané APK 1.41.0+55. Kontrola neodeslané změny senzorů (N-4) a vazba backoffu prázdné obnovy na generaci účtu (RUN5-NAL-3) jsou až od vydaného APK 1.43.0+57 (instalace hlášena 4. listopadu 2026), tedy i ve vydaném APK 1.44.0+58; v APK 1.42.0+56 nejsou (viz odstavec o návratu na účet A níže). Chrání sdílený telefon: senzory účtu A se nemají zobrazit účtu B ani se odeslat do jeho serverové zálohy.

První vrstvou je [úklid přepnutí účtu](uklid-uctu.md). `smazOsobniNastaveni` maže mezi osobními preferencemi i `sensor_sessions_v1` a `sensor_sessions_owner_user_id`. Čekající smazání `sensor_sessions_tombstones_v1_<id>` záměrně ponechá: jsou uložená pod id účtu a po návratu toho účtu se dopošlou. Naplánované připomínky konce životnosti úklid rušil už dříve přes `SensorReminderService.cancelAll`.

Druhou vrstvou je pojistka `_zahodCiziSeznam` na začátku `getAll`. Porovná uloženého vlastníka s id z `AccountScope`. Zahodí seznam jen tehdy, když jsou obě hodnoty známé a liší se; potom smaže seznam i vlastníka, vynuluje šestihodinový backoff prázdné obnovy této instance, zvýší `revision` a vrátí prázdno. Neznámý vlastník, neznámé id nebo výjimka seznam ponechají (fail-open jako P-01). Protože `getAll` volají i `_start`, `push` a `pullIfEmpty`, cizí seznam se po zahození nepřipojí k nově přidanému senzoru ani neodejde do druhého účtu. Pojistka porovnává jen číselné id; změnu serveru se stejným id řeší první vrstva (`jePrepnutiUctu` porovnává server i id).

Účet B potom dostane svou evidenci standardní obnovou do prázdna popsanou v další části; obnoví-li `SyncService` aspoň jednu relaci, přeplánuje připomínky. Zahozený seznam se v telefonu neobnovuje. Po návratu na účet A se jeho relace vrátí ze serveru jen v té podobě, kterou předtím stihl odeslat push. Od vydaného APK 1.43.0+57 (je i ve vydaném APK 1.44.0+58, ve vydaných APK od 1.46.0+60 včetně 1.46.2+62 nainstalovaného 17. 11. 2026 a v současném kódu repozitáře) proto změna N-4 (`fdae7ee38`) vede trvalou značku neodeslané změny `unsentKey` (`sensor_sessions_unsent_v1`): `_start` a `updateSession` ji přes `_save(…, neodeslano: true)` zapíší dřív než seznam (má-li služba API klienta) a úspěšný push téhož účtu ji smaže, jen pokud se mezitím nezměnila. `AppDatabase.pocetNeodeslanych` ji u neprázdného seznamu počítá jako `senzory` (při chybě čtení 1), takže kontrola před přihlášením jiného účtu nebo serveru (`_odmitnoutKvuliNeodeslanym`) přepnutí odmítne, dokud se změna neodešle nebo ji uživatel vědomě nezahodí (`AppDatabase.zahodNeodeslane`). Šestihodinový backoff prázdné obnovy platí od RUN5-NAL-3 (`5b19dbe70`) jen pro tutéž generaci účtu (`_lastEmptyPullGenerace`), takže první obnova dalšího účtu na backoff předchozího účtu nečeká. Ve vydaném APK 1.42.0+56 obojí chybí: kontrola neodeslaných záznamů místní evidenci senzorů nepočítá a služba nevede příznak, zda poslední push uspěl, takže relace zadaná nebo změněná, kterou push ještě neodeslal (typicky bez připojení), se přepnutím bez upozornění ztratí. Při běžném úklidu se tam vlastník smaže dřív, než ho pojistka uvidí, a backoff singletonu zůstane: pokud předchozí účet během posledních šesti hodin narazil na prázdný server, první obnova dalšího účtu v témže běhu aplikace může čekat do jeho konce. Obojí je zdrojový závěr bez běhu aplikace.

Evidence, úklid ani pojistka nevstupují do glukózových alarmů, výběru zdroje ani zobrazované glykémie. `SensorSessionService` nemá v alarmových službách volajícího (z `LibreLinkUpService` se používá jen statické `defaultDurationFor`) a `liveDataMaxAge` výslovně neslouží alarmům. Změna se týká karty životnosti na Přehledu, rozcestníku senzorů a informativních připomínek konce životnosti.

## Obnova serveru jen do prázdna

`pullIfEmpty` nejprve čte lokál. Neprázdný vrací 0. U prázdného nejdřív čeká na flush, načte čekající id a teprve pak posoudí šestihodinový backoff (od vydaného APK 1.43.0+57 jen v téže generaci účtu, viz oddíl o přepnutí účtu výše). Nastaví jej jen skutečně prázdný serverový rows list; neHTTP chyba, ne všechny nevalidní/tombstonované řádky. Force obchází backoff, ne počáteční neprázdný lokál.

GET používá klientův výchozí limit 20, bez cursoru. Každý fromWire výsledek s čekajícím id se vynechá. Po síti se znovu čte lokál a neprázdný zabrání obnově. Pak se uloží celá obnovená sada a vrátí její původní počet; místní trim může uložit méně historie.

Druhý check není atomický se `_save`, tombstone snapshot se po GET znovu nevyhodnocuje a operace nemá vlastní capture/check generace. Vnější SyncService má kontrolu generace před a po senzorové oblasti, ale tato služba nevyvozuje, že uvnitř každého await kroku proběhne ochrana. I čtecí chyba přeložená getAll na [] může umožnit pokus obnovy. Tyto meze zůstávají source-only, bez reprodukce účtu nebo zařízení.

SyncService volá `pullIfEmpty`, potom `push`; jen pokud obnovený počet>0, plánuje `rescheduleAll(await getActive())`. Samotný pull žádný plán neuloží. Plán není skutečné doručení.

## Návrh aktivace a skuteční volající

Hub načte všechny aktivní relace, živé rodiny a serverové detected. Null serverový návrh dovolí fallback z telefonního LLU `sensorInfo`; již tracked návrh UI schová. `fetchDetected` vyžaduje available==true a parsovatelný activated_at, přesný true pro alreadyTracked, num days.toInt nebo fallback 14. Chyby a nedostupnost nerozlišuje: vrací null. Návrh si sám neprověřuje stáří ani místní dedup.

Lokální `isActivationTracked` porovnává všechny relace včetně ukončených. Shodné neprázdné sérium vyhraje bez ohledu na rodinu. Jinak vynechá jinou známou rodinu a zkusí absolutní rozdíl startů <=12 hodin. Časová větev platí i při dvou rozdílných neprázdných sériích. Jde o vlastní toleranci navazující na existující CALC-SENSOR-DETECTED-MATCH a FIND-D3-718, nikoli o nový důkaz identity hardwaru.

Potvrzení Libre návrhu hledá `activeForFamily('libre')`; pokud existuje, cíleně jej vymění, jinak přidá. Vloží `libre2plus`, `auto_llu`, activation time a serial. Až potom caller přeplánuje připomínky a při platném kontextu nabídne skladový dotaz. Průvodce `SensorLifetimeStep` naproti tomu používá `addSensor`, neukončí starou relaci, neodečítá sklad a ve svém save zde nevolá scheduler.

Dialog úpravy volá update a potom reschedule; volajícímu nevrátí novou relaci, proto nenabízí novou spotřebu. Nové přidání/výměna po reschedule vrátí model a rodič teprve položí skladový dotaz. Ten provede consume s vlastním idempotency klíčem a až potom update supplyDeducted. Helper v UI považuje i Dio 409 za úspěch; samotný flag přitom znovu nic neodečítá. Příznak není serverový receipt a návrat update může být null pro mezitím chybějící relaci.

## Katalog, přesný odpočet a viditelnost

| Normalizovaný typ | Vlastní výchozí dny |
|---|---:|
| libre2plus, libre3plus | 15 |
| libre3, libre2 | 14 |
| dexcom_one_plus, dexcom_g6, dexcom_g7, dexcom | 10 |
| syai_tag, syai | 14 |
| neznámý/null | 14 |

`clampDuration` bere int a omezuje 1–30; null znamená 14. Mobilní deserializéry před ním volají num.toInt, tedy useknutí, nikoli serverový Python round. Nelze tvrdit numerickou paritu všech nevalidních vstupů. `presetForWizardSensorType('libre2')` zvolí model libre2plus, a tudíž může následný katalogový výběr mít 15; přímý defaultDurationFor('libre2') má 14. Neznámý konkrétní model se známou předponou může mít rodinu libre, dexcom nebo syai, ale label Senzor a délku 14. Rodina syai rozpozná model syai_tag i ID zdroje syai. Předvýběr dialogu mapuje zdroj syai na model syai_tag. Jde o vlastní aplikační pravidla, bez potvrzení výrobce nebo klinického přijetí.

Evaluate ignoruje endedAt: konec=start+N×24h, remaining=konec-now. V přesném konci už overdue, ale 0 dní navíc; po konci ceil překročení. Kladné zbývající dny jsou floor; <=2×24h je ending, větší ok. Mobilní enum nemá ended. Caller proto pro běžnou kartu vybírá aktivní, zatímco server svůj ended response tvoří jinak. Future start služba nezakazuje; progress jej omezí na plno, nikoli opraví datum.

Plnost UI je `remainingFraction=1-progress`. Progress omezuje uplynulý podíl 0..1. Neobsahuje nový clock. `statusText` má po expiraci dvě ARB věty, jinak <1 celá hodina, <24 celé hodiny, při zbývajících dnech<3 přesné dny nebo dny+hodiny a dál celé dny. Aktuální česká věta je „Životnost vypršela — možná jste zapomněli zaznamenat výměnu“. Přesný konec se formátuje lokálně s HH:mm, dnem a měsícem, bez roku. Textové hodnoty všech 9 klíčů v cs/en/sk jsou v podkladech. Fallback modelového labelu Senzor zůstává hardcoded český.

`isSupersededByLiveSensor` nezmění stav overdue. True vrátí jen pro overdue při neprázdné sadě živých rodin, pokud vlastní rodina v sadě chybí nebo ji kvůli neznámému či null typu nelze určit. Je-li vlastní známá rodina v sadě, výzva zůstane. Dodanou množinu sám neověřuje. Helper calleru bere poslední kandidáty z tříhodinového lookback s limitem 500; jde o jinou otázku než 15min čerstvost glykémie. Dashboard takový řádek vynechá, hub a detail pouze změní větu; barva zůstane varovná. Když živá data nejsou, výzva zůstane. Připomínky tuto živost neprověřují: plánují podle evidovaných relací a vlastních prahů 2/1,nejvýše 6slotů. Tuto službu nelze vydávat za podmínku při skutečném doručení nebo automatickou změnu glukózových alarmů.

<a id="ulozeny-cas-n21"></a>
## Uložený čas a změna pásma

Tato část popisuje kód od změny RUN5-NAL N21 (`1d4fc0e2`), tedy poprvé vydané APK 1.42.0+56, dále vydané APK 1.44.0+58, vydaná APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i současný kód repozitáře, nikoli vydané APK 1.41.0+55. `SensorSession.toJson` ukládá `startedAt` a `endedAt` jako UTC okamžik ve tvaru ISO 8601 se „Z“; `fromJson` řetězec načte a převede do místního času telefonu. Hodnoty uložené dřívějším tvarem bez posunu Dart čte jako místní čas, takže se zobrazí stejně jako dřív. Při dalším `_save` se přepíšou do nového tvaru podle pásma platného v tu chvíli.

Po změně pásma telefonu tak začátek i očekávaný konec (`evaluate` = začátek + N × 24 h) zůstávají stejným okamžikem a karta je ukáže v novém místním čase. Ve vydaném APK se uložený místní čas „zamrazil“ jako hodiny na zdi a konec životnosti se posunul o rozdíl pásem. Serverový tvar (`toWire`/`fromWire`) byl v UTC už předtím a výpočet `evaluate` se nemění.

Meze: hodnota ve starém tvaru, která se poprvé přepíše až po cestě, se převede s novým pásmem a dřívější posun v ní zůstane. Nejednoznačnou hodinu přechodu na zimní čas (25. 10. 2026, 2:00–3:00) starý tvar nerozlišil; nový ji nese jednoznačně. Místní zobrazení závisí na pásmu, které zná běžící aplikace; po změně pásma aplikace radí nové spuštění ([upozornění na změnu pásma](../uzivatel/zmena-casoveho-pasma.md)).

## Rozsah ověření

Celý současný zdroj a všech 73 individuálních významů prošly zdrojovým přezkumem a jeho nezávislou kontrolou. Nativní průchod, síťový běh, skutečné preference, zařízení ani klinická vhodnost tím nejsou ověřeny. Konkrétní doložené meze jsou uvedeny u jednotlivých operací. Změny N3 a N21 jsou popsány ze zdroje HEAD `b683d6af` (oba soubory bajtově shodné i na `15d032fd`); aplikace ani projektové testy se pro ně v dokumentaci nespouštěly.

<a id="mobilni-clen-1"></a>
## Mobilní člen pravidla CALC-SENSOR-EXPECTED-LIFETIME

Mobilní evaluate používá celé mikrosekundy a absolutní bloky 24 hodin; přesný konec již znamená overdue s 0 dny navíc. endedAt do výpočtu nevstupuje. Progress se omezuje na rozsah 0 až 1; to neopravuje budoucí datum nasazení. [Serverový člen](senzorove-relace-zivotnost.md#calc-sensor-expected-lifetime) je doložen zvlášť. Tento zdrojový dodatek není nový algoritmus ani rozšíření dřívějších vykonaných případů.

<a id="mobilni-clen-2"></a>
## Mobilní člen pravidla CALC-SENSOR-DURATION-DEFAULTS

Mobilní num.toInt usekne desetinnou část před omezením 1 až 30; serverový Python round má jiné chování. Přímé libre2 má výchozích 14 dní, zatímco průvodcový preset libre2 vybere libre2plus a jeho 15 dní. Jde o vlastní evidenční předvolby. [Serverový člen](senzorove-relace-zivotnost.md#calc-sensor-duration-defaults) je doložen zvlášť. Tento zdrojový dodatek není nový algoritmus ani rozšíření dřívějších vykonaných případů.

<a id="mobilni-clen-3"></a>
## Mobilní člen pravidla CALC-SENSOR-DETECTED-MATCH

Mobil porovnává i ukončené místní relace: přesná shoda sériového čísla má přednost, pak se pro slučitelnou nebo neznámou rodinu zkouší rozdíl startů nejvýše 12 hodin. Časový match může platit i pro dvě různá neprázdná sériová čísla; není důkazem totožného fyzického senzoru. [Serverový člen](senzorove-relace-zivotnost.md#calc-sensor-detected-match) je doložen zvlášť. Tento zdrojový dodatek není nový algoritmus ani rozšíření dřívějších vykonaných případů.
