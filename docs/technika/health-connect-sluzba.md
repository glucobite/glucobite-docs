# Health Connect: čtení, oprávnění, agregace a cache telefonu

Tato kapitola popisuje celou současnou `health_connect_service.dart` (1 222 řádků): 73 individuálních definic a 22 stabilních callback rolí. [Úplná reference](../reference/mobile/health-connect-sluzba.md), [oprávnění pro provozní tep](cgm-cache-opravneni.md), [serverový příjem a čas](health-connect-ingest-cas.md) a [priorita nositelností](priorita-wearables.md) oddělují související vrstvy. Ověření je pouze ze zdroje; platforma, skutečné úložiště, účty, síť a aplikace se při dokumentování nespouštěly.

Nativní [chybová smlouva místní knihovny](health-fork-chybove-vetve.md) rozlišuje zachycené selhání `getData` od úspěšného prázdného seznamu. [Vlastní symboly forku](../reference/android/health-fork.md) a [původ převzaté knihovny](../reference/android/health-upstream.md) jsou samostatná reference; zdejší služba ani její ID se tím nedokumentují znovu.

## Kdo službu používá

Injection registruje singleton `HealthConnectService` a předává jeho `fetchDayData`, `syncDailyToServer` a `syncHRTimelineToServer` jako callbacky samostatnému `HealthConnectForegroundSync`. Ten řídí probuzení, intervaly, doplňování a stránkování řady. Služba popsaná zde sama nemá timer, plánovač ani pracovní smyčku. DashboardPage zahájí foreground cestu při studeném startu a resumed, při paused/dispose časovač okolní služby zastaví.

GarminSetupPage používá dostupnost, kontrolu, request a seznam zdrojů z cache. GarminDashboardPage čte cache nebo dnešní data a po novém fetch je může samostatně odeslat; ruční refresh čeká na denní upload před obnovou serverového denního přehledu. Některá odeslání volá bez čekání. DashboardBloc vytváří vlastní instanci pro volitelnou HR řadu, nikoli další singleton. Vezme cache s neprázdnou timeline, jinak zkusí nové čtení. BackgroundCgmService má UI permission sondu s pěti sekundami; background monitoring pracuje s uloženým mostem, nikoli s tímto přímým HC čtením.

Nová instance neznamená nezávislý celý guard: token a počet aktivních volání jsou static v jednom isolate. Instanční je pouze cache dosažitelnosti kanálu. Žádná z těchto struktur není AccountScope nebo uživatelská generace. HTTP používá předané Dio; zjištění HC oprávnění samo nevyžaduje cloudové přihlášení.

## Šest oprávnění a devět datových typů

| Skupina | Android permission a český label |
|---|---|
| steps | READ_STEPS — Kroky |
| sleep | READ_SLEEP — Spánek |
| heartRate | READ_HEART_RATE — Tepová frekvence |
| restingHeartRate | READ_RESTING_HEART_RATE — Klidový tep |
| oxygenSaturation | READ_OXYGEN_SATURATION — Saturace kyslíkem |
| caloriesBurned | READ_TOTAL_CALORIES_BURNED — Spálené kalorie |

Čtyři spánkové typy ASLEEP/DEEP/REM/LIGHT odpovídají jedné skupině sleep. Vlastní nativní request žádá navíc Exercise, které tato služba nečte a nezahrnuje do šestice. České názvy v tomto katalogu jsou hardcoded, nejde o ARB lookup.

`fromAndroidPermissions` projde katalog v enum pořadí: přesná shoda názvu patří do granted, ostatní do missing. Všech šest znamená granted, jakákoli chybějící skupina denied. Prázdná platná odpověď znamená denied 0/6. Null nebo chyba dotazu je unknown, nikoli denial. Přímý konstruktor statusu však pouze ukládá předaná pole: nevaliduje jejich soulad a neprovádí obranné neměnné kopie sad.

`canAttemptRead` není `isGranted`: propustí granted, partial i unknown a odmítne pouze denied s prázdným granted. Metoda `hasPermissions()` vrací právě tento pokusový bool. Samotné `fetchDayData` navíc tuto gate nevyhodnocuje před každým skupinovým čtením. `shouldAskForPermissions` se počítá jen pro denied bez granted; aktuálně nebyl nalezen jeho přímý produkční caller. `isPartial` skutečně používá GarminSetupPage.

`heartbeatValue` mapuje unknown→null, granted→true a ostatní známý stav včetně partial→false. CheckPermissions dorovná pouze HC položku a společný čas reporterové cache. Null v helperu znamená odstranění klíče, nikoli uložení bool false. Chyba tohoto best effort zápisu nezkazí již získaný status; chyba předchozího guardu může metodu ukončit před cache try. Tuto vazbu popisuje [pravidlo tří stavů a cache](cgm-cache-opravneni.md#tri-stavy).

## Nativní dotaz, žádost a text v UI

Android 14+ `getGrantedPermissions` přes vlastní kanál čte PackageManager. Pouze přesný error `HC_UNSUPPORTED_SDK` přejde na `Health.configure/hasPermissions(_types)` a coarse stav vše/nic. MissingPlugin nastaví instanční nedosažitelnost kanálu a vrátí unknown. Jiná chyba, null nebo neurčitá plugin odpověď zůstane unknown. Kontrola sama dialog neotevírá.

RequestPermissions pořídí status předem, zavolá native request s tříminutovým timeoutem a potom pořídí nový status. Vrácenému seznamu z dialogu nedává důkazní váhu; používá jej jen v diagnostice. `changed` je čistý nárůst `after.granted.length`, nikoli množinový rozdíl. Nově udělená jiná skupina při stejném počtu tedy nezmění tento bool. `dialogUnavailable` znamená null/timeout/native chybu, nikoli ověření, že se dialog fyzicky nezobrazil.

Getter `systemWontAskAgain` je odvozená UI heuristika: žádný nárůst počtu, žádná technická nedostupnost a známý neplný status. Nečte USER_FIXED a sám neprokazuje dvě odmítnutí nebo nemožnost budoucího dialogu. Skutečný caller může přesto zobrazit větu „Android už dialog nezobrazí…“. To je současný text aplikace, nikoli silnější platformní důkaz. Nativní HC_BUSY brání druhému běžícímu requestu; Dart metoda vlastní busy zámek nemá.

Pětisekundová permission sonda a tříminutový request timeout nezruší podkladový Future. Before/after statusy ani ostatní pluginová čtení nemají v této službě jednotný časový strop. CheckPermissions může později dorovnat heartbeat most i po skončení vnější sondy.

OpenSettings zkusí intent `HEALTH_HOME_SETTINGS`. Pouze při `canLaunchUrl==false` přejde na `https://play.google.com/store/apps/details?id=com.google.android.apps.healthdata` s externalApplication. Bool samotného launchUrl se ignoruje; false po předběžném true už druhou cestu nezkusí. Metoda vrací void, chybu jen loguje a sama po návratu neověřuje granty.

## Guard rozlišuje souběh a nedokončený běh

```mermaid
flowchart TD
    A[HC operace] --> B{Kanál dosažitelný?}
    B -->|ne| X[blocked náhradní výsledek]
    B -->|ano| C{Prefs a breaker}
    C -->|nedostupné nebo čas ještě trvá| X
    C -->|průchod| D{Stará značka s jiným tokenem?}
    D -->|ano| E[Přičíst strike a odstranit starou značku]
    E --> F{Alespoň 2 strikes?}
    F -->|ano| G[Breaker na 6 hodin]
    G --> X
    F -->|ne| H[Připojit aktivní volání]
    D -->|ne| H
    H --> I[Zapsat timestamp a token, await body]
    I --> J[finally: snížit počet a poslední volání smaže značky]
```

`_isUiIsolate` zkouší existenci kanálu metodou isAvailable; vlastní návratový bool pro tuto otázku ignoruje. Odpověď i jiná chyba než MissingPlugin znamenají dosažitelný kanál; MissingPlugin false. Výsledek se v instanci drží bez TTL. Není to totéž jako dostupný HC nebo obecná záruka, že nativní operace neselže.

Guard nejprve řeší prefs a `breakerUntil>clockMs`. Potom nenull inflight se starým/chybějícím tokenem považuje za nedokončený dřívější běh. Dvě takové události spustí šestihodinový breaker a reset strikes. Nedokončené volání mohlo souviset i s jiným ukončením aplikace; kód nedokazuje konkrétní příčinu pádu. Neověřuje stáří inflight timestampu.

Současný token se vytvoří z reálného času a Random, nejde o bezpečnostní credential. Stejný token rozpozná souběh v jednom isolate, aktivní počítadlo ponechá značku do konce posledního volání. Těla se však neserializují. Dvojice Future.wait zápisů nebo mazání není transakce a bool výsledky prefs se nevyhodnocují. Statiky nejsou sdíleným mutexem několika isolate.

Komentář „nikdy nevyhazuje“ není obecná vlastnost `_guarded`: po získání prefs má metoda try/finally, ne catch body. Body, pozdější čtení/zápisy prefs nebo cleanup mohou propustit výjimku; chyba ve finally může zakrýt předchozí výsledek. Po úspěšně vráceném body resetuje strikes i tehdy, když jeho legitimním výsledkem je false, null nebo cache. Reset není důkaz čerstvého kompletního native čtení.

## Časová okna a šest oddělených čtení

Dnešek je místní půlnoc z `clock` až nynější `clock`. Historický den končí následující kalendářní půlnocí, proto nemá natvrdo 24 hodin při přechodu letního času. FetchDayData používá kalendářní složky vstupu; dnešek a budoucnost deleguje do dnešní metody, budoucnost neodmítá chybou.

Spánek má vlastní okno: předchozí den 18:00 až vybraný den 14:00. Ani při ranním dnešním čtení jej služba nezkrátí na právě teď. Všechny body stále poskytuje HC; služba nevymýšlí budoucí měření. Kroková, HR, RHR, SpO2 a kalorická okna jsou denní.

Skupiny se awaitují postupně: steps, sleep, heartRate, restingHeartRate, spo2, calories. Preference Garmin v této vrstvě nesnižuje počet těchto čtení — uplatní se až později v parseru. `_readGroup` při výjimce přidá skupinu do failed a vrátí []; úspěšné prázdno failure nezapisuje. Fork pluginu bez permission může vrátit úspěšné prázdno; výjimku nativní čtecí cesty vrací jako PlatformException. Čtyři sleep typy jsou jedna skupina; chyba uvnitř postupného pluginového čtení typů může zrušit odpověď celé skupiny.

Pokud selže všech šest, dnešek zkusí cache a historie vrátí null. Při částečném selhání se zbylé metriky použijí. Pluginový set dedup doplní HR a SpO2 výběr na přesný typ a UTC mikrosekundový čas. HR timeline obsahuje pouze HEART_RATE, timestamp z dateFrom, numericValue.toInt a vzestupné řazení. RHR do grafové řady nevstoupí. Dále se čtou prefs a podkladový status READ_STEPS, parser a případně dnešní cache. Jde o několik snapshotů, nikoli jednu transakci nebo průběžný stream.

## Vlastní pravidla agregace

| Metrika | Co parser skutečně vrací |
|---|---|
| Kroky | Při označeném steps failure null. Jinak kladný nepřekryvový součet; nula pouze se svědkem, přístupem READ_STEPS a bez preference Garmin. |
| Spánek celkem | Sjednocení intervalů ASLEEP a všech tří fází, vlastní coverage oddělená od fází; kladné sekundy, jinak null. |
| DEEP/REM/LIGHT | Jen fáze, seřazené prioritou zdrojů a se společnou coverage; kladné sekundy jednotlivé fáze, jinak null. |
| HR a RHR | Dvě oddělené řady čísel, prostý bodový průměr a round; při Garmin preferenci oba null. |
| SpO2 | Prostý bodový průměr numericValue bez round; parser nepřidává škálování ani fyziologický limit. |
| Kalorie | Nepřekryvový součet jen bez preference Garmin; do modelu jen kladný výsledek, jinak null. |

Svědek pro nulu kroků je neprázdné steps nebo hr nebo hrTimeline. Poslední dvě řady zahrnují HC podklady, nikoli serverovou Garmin denní hodnotu. Nestačí pouze čtení bez výjimky: pro nulu je navíc nutné explicitní oprávnění ke krokům. Kladný součet má jinou větev a tato permission podmínka se na něj v parseru znovu neaplikuje. `stepsReadGranted` má veřejný default true kvůli původním izolovaným vstupům, ale produkční fetch jej zadává výslovně z nového statusu. Nejde o fyzické potvrzení nehybnosti nebo o klinický výsledek.

Kalorie tuto nulovou politiku nepřebírají. Null/zero rozdíl je vlastní pravidlo aplikace o chybějícím údaji; komentář o metabolismu není v tomto přezkumu převzat jako nezávislý odborný důkaz.

Most `_toSamples` drží původní bod v tag, typ v metric a sourceName jako zdroj. Nenumerické value dostane 0.0. Externí priority sčítají kladné délky všech intervalů daného zdroje, potom počet záznamů, jméno, from a to. Tato délka priority není sjednocené pokrytí. Nepřekryvový součet počítá poměrnou hodnotu dosud nepokryté části; nulový nebo obrácený interval má bodovou větev 1 ms. Celkový double se až nakonec zaokrouhlí na int.

Pro fáze se naproti tomu po každém claim zkracují nepokryté milisekundy na celé sekundy. Fázové konflikty se rozhodnou prioritou; obecný ASLEEP se do jejich coverage nezapojí. Celkový spánek má samostatnou coverage přes obecný spánek i fáze.

Instant dedup vybírá na klíči metrika plus přesný UTC mikrosekundový čas dateFrom. Nejde o minutu, časovou toleranci ani průměr několika hodnot. Dvě metriky HR a RHR v témže čase zůstanou odlišné. Prioritní řazení má při stejném source/from/to rovnocenné prvky bez dalšího value tie-breaku; nelze proto tvrdit univerzální nezávislost všech možných konfliktů na pořadí vstupu.

Preference se čtou jen pro steps, heartRate a calories a jen přesná garminCiq větev zde potlačí odpovídající agregát. Auto, Health Connect a Oura nejsou v této službě plným serverovým resolverem zdrojů. Spánek, SpO2 a již sestavená HR timeline zůstávají; preference HR tedy sama neruší přenos všech tepových bodů.

DataSources je seznam neprázdných názvů pouze ze steps, sleep a hr. SpO2 a calories se do této sady samostatně nepřidají; neprovádí se trim, abecední sort ani provenance vítězů. V sadě může zůstat i zdroj metriky potlačené Garmin preferencí. Není to úplný seznam všech měřicích zařízení ani seznam zdrojů skutečně použitých pro každou výslednou metriku.

`parseData` samo data znovu neřeže na date, nekontroluje finite hodnoty, fyziologické rozsahy nebo smysluplnost všech intervalů. NumericHealthValue cast a převody mohou vyhodit. V běžné produkční cestě výjimka skupiny vede k prázdnému vstupu a null odpovídajících hodnot. Při přímém volání parseru se ale explicitně nulují jen kroky pro steps failure; nesmí se mu připsat univerzální validace všech libovolně nekonzistentních kombinací vstupů.

## Den, řada a serverové potvrzení

Ve vydaném APK 1.44.0+58, ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v současném kódu repozitáře (N19, [run5](../zmeny/vydani.md#run5-nenasazeno)) denní upload model bez jediné hodnoty neodešle a vrátí false bez požadavku; starší APK 1.41.0+55 jej odešle. Za hodnotu se počítá i nula a neprázdná řada tepu ([pravidlo prázdného dneška](health-connect-popredi.md#prazdny-dnesek)). Denní upload sestaví YYYY-MM-DD z `data.date` a POST `/api/v1/health-connect/daily`. Přenese nullable metriky, dataSources jako čárkami spojený řetězec a source health_connect. Metoda na request čeká; označení non-blocking v komentáři se týká některých volajících bez await. Návrat true je dokončený post bez výjimky, nikoli parsování per-item přijetí. Server současně používá vlastní consent/auth a COALESCE upsert; null klientské pole proto běžně nevymaže dřívější serverovou hodnotu. Případná pozdější chyba klienta sama neprokazuje, že commit nenastal.

Tepový upload vrací true pro prázdný seznam bez requestu. Jinak posílá všechny body jedním POST `/api/v1/health-connect/heart-rate-batch`. Datum payloadu bere ze skutečného DateTime.now i při historických points. Časy jednotlivých bodů serializuje HRDataPoint.toJson do UTC ISO s pásmem; současný server ukládá podle těchto timestamps a payload date zde nevyužívá jako hranici dne.

Samotný upload nemá stránkování nebo kontrolu 2 000 bodů. ForegroundSync jej volá po dávkách, přímý GarminDashboardPage může předat celou řadu. Přijímací schema serveru požaduje aware timestamp, tep 20–300, název zdroje nejvýše 100 znaků a nejvýše 2 000 bodů. Jsou to validační podmínky aplikace, nikoli klinická norma. Tato metoda je neprovádí znovu. Response saved/skipped/in_batch_duplicates/in_batch_conflicts ignoruje; true může znamenat i nulový počet nově vložených bodů.

Oba uploady zachytí chybu a vrátí false, nevedou vlastní frontu, retry, idempotency receipt ani kontrolu generace účtu. Dio a jeho autentizaci dodává caller. Nejde o jeden společný atomický denní a HR upload: souhrn může uspět a řada selhat. Chování markerů a opakování patří foreground službě a zůstává samostatným blokem.

## Cache zachovává méně než živý výsledek

Cache používá dvě pevné securestorage položky `health_connect_cache` a `health_connect_cache_time`. SaveCache nejprve zapíše modelový JSON a potom čas skutečného DateTime.now. Dvojice není transakce; chyba nebo souběh může vytvořit jinou dvojici obsahu a času. Vnější fetch může po cachewrite chybě vrátit fallback místo právě vypočtených dat.

Getter čte oba klíče mimo svůj JSON catch. Chyba securestorage read se proto může předat volajícímu. Chybějící nebo neparsovatelný čas dává null. TTL podmínka je `difference.inMinutes > 30`: 30 minut a 59 sekund stále projde, od 31 celých minut se cache odmítá. Budoucí razítko projde také. Datum modelu se s dneškem neporovnává; cache vytvořená před půlnocí tak může po půlnoci ještě projít. Komentář „cache pouze dneška“ je pravdivý pro větev zapisující data, nikoli absolutní záruka dne při pozdějším čtení.

HealthConnectData.toJson/fromJson nepřenáší HR timeline ani modelové pole readFailed. Po cache reloadu má timeline výchozí prázdný seznam a readFailed výchozí prázdnou sadu. Ta nepotvrzuje kompletní nové čtení. Produkční parseData používá výsledek hcWithReadFailures, které vrací nový model s kopií failure sady; původní mezivýsledek nemutuje. To vysvětluje, proč DashboardBloc z cache obvykle nemůže obnovit HR graf a přechází k novému fetch; denní agregáty a názvy zdrojů přitom vráceny být mohou. Cache není označena jako původem starý náhradní výsledek, takže caller musí respektovat její vlastní date a uvedené meze.

Klíče nemají suffix účtu a tato služba nemá vlastní AccountScope/epoch nebo invalidaci při změně identity či preference. Přečtený explicitní centrální seznam úklidu tyto dva názvy neobsahuje. To je doložená vlastnost kódu, ne tvrzení pozorovaného přenosu údajů mezi účty nebo telefonního incidentu. V tomto bloku se žádná skutečná storage nečetla a žádný účet nepřepínal.

Popsaný stav vychází z aktuálního kódu a nezávislého přezkumu všech 73 definic. Samotná aplikace, oprávnění telefonu ani serverové požadavky při tomto přezkumu spuštěny nebyly.

<a id="calc-hc-mobile-step-zero"></a>
## Kdy telefon vytvoří nulu kroků

**CALC-HC-MOBILE-STEP-ZERO.** Výstup je počet kroků nebo `null` (neznámý údaj). Jde o vlastní pravidlo aplikace. Nula podle tohoto pravidla sama nepotvrzuje fyzickou nehybnost, nasazení zařízení ani úplnost dne.

Vstupy tvoří seznam krokových záznamů, tepových záznamů a již sestavené tepové řady, preference zdroje kroků, bool oprávnění `READ_STEPS` a příznak chyby čtení kroků. Počet kroků vzniká intervalovým součtem bez překryvů, pokud preference není přesně Garmin CIQ. Ostatní preference zde tento součet neblokují.

Svědek nuly platí právě tehdy, když současně není vybrán Garmin CIQ, oprávnění kroků je potvrzené, čtení kroků neselhalo a alespoň jeden ze tří uvedených seznamů není prázdný. Kontrola svědka nevyžaduje shodný název původního zdroje kroku a tepu; pracuje s těmito seznamy Health Connectu.

Pořadí výsledku je přesné: selhané čtení kroků dává `null`; jinak kladný součet dává tento počet; jinak platný svědek dává `0`; zbývající případy dávají `null`. Kladný součet proto nemá tutéž podmínku oprávnění jako větev nuly. Při preferenci Garmin CIQ se součet neprovede a svědek je zakázán. Přímé volání parseru má výchozí oprávnění `true`, produkční čtení je předává výslovně podle zjištěného stavu.

| Ručně odvozený vstup | Výsledek |
|---|---|
| Všechny tři seznamy prázdné, čtení bez chyby | `null` |
| Kroky prázdné, tep přítomen, oprávnění ano, čtení bez chyby | `0` |
| Stejný vstup, oprávnění ne | `null` |
| Součet 20, oprávnění ne, čtení bez chyby | `20` |
| Součet 20 a příznak selhání čtení kroků | `null` |
| Preference Garmin CIQ a tep přítomen | `null` |

Tabulka je odvozená z větví zdroje, tento parser v ní nebyl spuštěn. Nenahrazuje ověření zdravotních dat nebo přenosu. Nefinitní nebo typově nesprávné vstupy mohou vyvolat výjimku; při nekladném součtu se dále rozhoduje svědkem. Parser seznamy sám znovu neomezuje datem. Serverové zachování starší hodnoty při `null` popisuje [denní slučování](health-connect-ingest-cas.md#calc-hc-daily-merge).

<a id="calc-hc-mobile-sleep-union"></a>
## Celkový spánek a navzájem vyloučené fáze

**CALC-HC-MOBILE-SLEEP-UNION.** Výstupem jsou celé sekundy celkového spánku a samostatně hlubokého, REM a lehkého spánku; nekladný výsledek každého pole se vrátí jako `null`. Je to vlastní způsob agregace dostupných záznamů, bez klinického potvrzení pravdivosti fází.

Čtení pro zvolený den žádá spánek od předchozího dne 18:00 do zvoleného dne 14:00. Toto okno se ani pro dnešek nezkracuje na nynější čas. Samotný `parseData` již vstupy datem znovu neořezává. `AWAKE` není jedním ze čtených spánkových typů a do popsaného součtu nevstupuje.

Pro fáze se nejdříve vyberou pouze `DEEP`, `REM` a `LIGHT`. Zdroje se seřadí sestupně podle součtu kladných délek jejich původních záznamů, poté podle počtu záznamů a názvu; uvnitř zdroje podle začátku a konce. Součet délek pro prioritu není délkou sjednocení. Všechny tři fáze sdílejí jednu mapu časového pokrytí, takže překrývající se část může přispět pouze první fázi v tomto pořadí. Obecný `ASLEEP` do této mapy nevstupuje.

Celkový spánek používá druhou nezávislou mapu pokrytí. Prochází původní pořadí seznamu a přijímá `ASLEEP` i všechny tři fáze. Překryv se v celkovém trvání nepřičte podruhé. Obecný záznam proto nevymaže výklad fází a zároveň se k nim nesčítá jako další celá noc.

Mapa pracuje v milisekundách a každé jednotlivé přidání nepokryté části zkrátí na celé sekundy. Nejde o jediné zaokrouhlení celého sjednocení. Krátké části tak mohou být časově pokryté a přesto přispět nulou; pořadí vstupu může u zlomků sekundy ovlivnit výsledek.

| Ručně odvozený vstup | Výsledek |
|---|---|
| `ASLEEP` 23:00–23:30 a `LIGHT` 23:30–07:00 | Celkem 28 800 s, LIGHT 27 000 s; ostatní fáze `null` |
| `ASLEEP` 00:00–01:00 a `DEEP` 00:00–01:00 | Celkem 3 600 s, DEEP 3 600 s |
| Dva různé zdroje popisují totožnou hodinu jednou jako DEEP a jednou LIGHT | Celkem 3 600 s, fázi určí popsaná priorita; hodina se nedělí automaticky napůl |
| Žádný záznam | Všechna spánková pole `null` |
| Dva navazující nepřekrývající se příspěvky po 500 ms | Oba jednotlivě 0 s; výsledné celkové pole `null`, i když sjednocení má 1 000 ms |

Jde o zdrojově odvozené příklady, nikoli zde vykonaný běh celé čtecí služby. Parser nemá úplnou validaci libovolně nekonzistentních objektů a nezaručuje klinickou přesnost zdroje. Obecné intervalové pomocníky a jejich izolované ověření je nutné odlišit od celého načtení telefonu, oprávnění, výběru spánku a následného serverového potvrzení.

Na tuto čtecí vrstvu navazuje [synchronizace na popředí](health-connect-popredi.md). Sdílenou [intervalovou a okamžitou deduplikaci](health-connect-deduplikace.md) doplňuje přesný rozsah [37 izolovaných případů](health-connect-overeni-dedup.md).
