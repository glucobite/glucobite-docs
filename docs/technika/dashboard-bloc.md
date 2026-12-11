# Jak hlavní Přehled skládá svůj živý stav

[Události, datové nosiče a stav](dashboard-udalosti-a-stav.md) doplňují tento řídicí tok o úplné smlouvy obou sousedních souborů, 36 stavových polí a pravidla kopírování; nejde o novou revizi zdejších algoritmů.

[Samostatně načítané karty a společná obnova](prehled-karty-a-obnova.md) doplňují datový bloc. [Úplná reference obrazovky, karet a obnovy](../reference/mobile/prehled-reference.md) pokrývá všechny čtyři navazující zdroje.

[Uživatelský Přehled](../uzivatel/prehled.md) · [Úplná reference blocu](../reference/mobile/dashboard-bloc.md) · [Čísla, graf a barvy](../medicina/zobrazeni-prehledu.md) · [Volba CGM](../medicina/volba-cgm.md)

`DashboardBloc` je vlastník prezentačního stavu hlavního Přehledu. Přijímá snapshoty místní databáze, živé Libre čtení a stav služeb a převádí je na `DashboardState`, který čte obrazovka. Hodnoty sám nenahrazuje náhodnými daty. Ze souboru `mock_cgm_service.dart` však skutečně používá statické funkce pro zónu, šipku a statistiky. Starý komentář o nezávislosti na `MockCgmService` proto nevysvětluje celý dnešní vztah.

Popsaný stav byl 24. října 2026 staticky porovnán s celým `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart` a relevantními volajícími. Tento blok nespouštěl aplikaci, DB, síť, nastavení, Health Connect, účet nebo alarm. Úzký syntaktický inventář obsahuje 70 vlastních definic;67 má nový individuální výklad,3 už měly platné karty. SHA, přesné rozsahy, časová osa a kontroly jsou v samostatné pracovní evidenci. Doklad zdroje není dokladem sestavení nebo nasazení.

## Cesta od obrazovky ke stavu

Route `/dashboard` vytváří `DashboardPage`. Její `BlocProvider` sestaví bloc z `getIt` a hned přidá `DashboardStarted`. Devět vstupů je `GlucoseReadingDao`, `InsulinDoseDao`, `MealEventRepository`, `SyncService`, `ConnectivityService`, `LibreLinkUpService`, `UserSettingsService`, `ProfileRepository` a sdílené `ApiClient.dio`. Bloc neotevírá vlastní databázi a nevlastní životnost těchto sdílených služeb. Health Connect si v pomocné metodě vytváří zvlášť.

Obrazovka přidává `DashboardSettingsUpdated` při oznámení změny nastavení i při návratu aplikace do popředí. Pro systémový stav `paused` přidává `DashboardForegroundPaused`; při `resumed` přidává nejprve settings event a potom `DashboardForegroundResumed`. Tato pořadová dvojice neznamená, že async handler nastavení skončí před handlerem návratu. Konstruktor registruje 19 handlerů bez vlastního transformeru; v instalovaném `bloc 8.1.4` jsou události ve výchozím nastavení zpracovávány souběžně. V `mobile/lib` nebyla nalezena změna globálního transformeru.

```mermaid
sequenceDiagram
    participant P as DashboardPage
    participant B as DashboardBloc
    participant S as Sync/Libre/Profile
    participant D as místní DAO a repository
    P->>B: vytvoření + Started
    B->>S: podmíněný sync bez čekání
    B->>S: případně await Libre historie
    B->>D: arbitrážní čtení / poslední hodnota
    B->>S: lokální nastavení + best-effort profil
    B-->>P: loaded + výchozí zjištěný stav
    B->>D: subscribe CGM, jídla, dávky a IOB
    D-->>B: snapshoty
    B-->>P: aktualizace konkrétních polí
    P->>B: paused / resumed
    B->>S: dva síťové timery stop / obnova
```

Při inicializaci je stav `loading`. Teprve úspěšný průchod úvodních awaitů nastaví `loaded`. Ačkoli `DashboardStatus` v sousedním stavovém souboru obsahuje i `error`, tento bloc jej ve svých handlerech nenastavuje. Neošetřená chyba inicializace tedy není automaticky uživatelskou chybovou kartou.

## Úvodní čtení a jeho skutečné pořadí

1. Bloc načte uložené hodiny grafu. Podle `lastSyncAttempt` zkusí spustit plný `SyncService.sync()` bez čekání, pokud poslední pokus není mladší 20 sekund. Nepředává omezený `glucoseLookback`. Sync sám odmítá souběžný běh/offline stav a hlídá vlastní generaci účtu.
2. Jsou-li Libre příznaky `isLoggedIn` i `isConnected` pravdivé, awaituje `syncHistoryIfNeeded`.
3. Načte prioritu CGM a nejvýše 200 nesmazaných řádků od `now−45 min` z `getRecentForArbitration`. Hodnotu vybírá společný `CgmSourceSelector`. Při žádném vybraném senzoru načte poslední nesmazaný řádek libovolného stáří/zdroje, aby mohl ukázat poslední známou hodnotu s odpovídajícím stářím. V současném kódu repozitáře ji po každém doběhnutém syncu znovu porovná [dorovnání poslední známé hodnoty](#posledni-znama-hodnota).
4. Načte lokální osobní cíle, přepínač vyhlazování, zrcadlo termínu kontroly a best-effort přepínač korekčního textu. Dostupný profil může přepsat `target_low`, `target_high`, `target_postmeal` a `next_appointment_at`. Cíle a termín zrcadlí do nastavení. Profilový ISO čas parsuje a převádí `toLocal`; chybějící/neparsovatelný termín zamýšlí jako žádný termín. Plánování připomínek spustí bez čekání.
5. Emitne `loaded`, stav konektivity/syncu, dostupnou hodnotu a její zónu, zdroj, rozpor, fallback, cíle, termín a hodiny. `hasLluConnection` zde vychází pouze z `isLoggedIn`, nikoli z logického AND s `isConnected`. `isMockMode` nastavuje false.
6. Teprve poté přihlásí datové proudy, listener změn IOB parametrů a časovače; HR načítá zvláštním požadavkem bez čekání.

Profilová větev má vnější catch, ale není transakcí lokálních změn: pokud například zápis nízkého cíle uspěje a další krok selže, dřívější přiřazení se nevrací. `getProfile` při startu nemá místní pětisekundový timeout použitý v pozdějším settings handleru. Závisí na chování síťové vrstvy. Většina ostatních úvodních awaitů vlastní catch nemá a může zabránit založení následných odběrů.

## Odběry: co přichází a v jakém výběru

| Odběr | Skutečný zdroj a omezení | Použití |
|---|---|---|
| Živé CGM | `LibreLinkUpService.glucoseStream` | Přímá Libre aktualizace hlavní hodnoty; není to společný push všech senzorů. |
| CGM graf | `GlucoseReadingDao.watchLastHours(savedHours)`; nesmazané, od cutoffu včetně, vzestupně dle timestamp | Graf, klientské souhrny a per-family cache. Cutoff vzniká při subscribe a nemá horní mez. |
| Jídla | `MealEventRepository.watchRecent(limit:50)`; DAO nesmazané, eventTime sestupně | Snapshoty jídel a značky; není to datumový odběr. |
| Probíhající sync | `SyncService.syncingStream` | Bool `isSyncing`; v současném kódu repozitáře při false navíc [dorovnání poslední známé hodnoty](#posledni-znama-hodnota). |
| Výsledek syncu | `SyncService.outcomeStream` | `!fullSuccess`, počet selhaných domén a blokovaných položek. |
| Konektivita | `ConnectivityService.onConnectivityChanged` | `isOnline`; není to kontrola serverového tokenu nebo skutečné dostupnosti backendu. |
| Dávky pro IOB | `InsulinDoseDao.watchRecentForIob()` | Nesmazané dávky v okně podle aktivních DIA; nový odběr po změně parametrů. |
| Dávky pro značky | `InsulinDoseDao.watchRecent(limit:30)`; nesmazané, timestamp sestupně | Posledních nejvýše 30 dávek. Query nevyžaduje posledních 24 h. |

Jídelní limit 50 ani dávkový limit 30 nejsou zárukou úplného okna 24 hodin. Nezávisí na přepínači 3/12/24 h a mohou obsahovat události mimo graf. Bloc jim nepřidá další datumový filtr; zobrazení značek je navazující úloha grafu. Jídelní repository převádí uložené snapshoty na entity, znovu nečte dnešní katalogové živiny pro každou událost. [Přesný kontrakt jídelního repozitáře](jidelni-repozitar.md).

## Aktuální CGM není totéž jako vstup grafové statistiky

DB handler nejprve mapuje **všechny** vydané řádky na `GlucoseReading(timestamp,value)`. Tato projekce odstraní informaci o zdroji a kalibraci. Pro metriky vybere timestamp přísně po `DateTime.now()−selectedHours`; rovnost vyřadí a horní mez času zde neexistuje. `calculateTir` a `calculateStats` tak dostávají i směs různých zdrojů, ručních a kalibračních bodů, pokud je proud dodal. Jde o bodové podíly, ne časově váženou serverovou statistiku. Vizuální `calculateTrend` dostává celou přijatou řadu a pro výpočet bere její poslední tři body. [Stávající přesná pravidla vstupu, TIR a šipky](../medicina/zobrazeni-prehledu.md) vysvětlují rovnice a jejich omezení.

Hlavní hodnota naopak jde přes `CgmSourceSelector.select` s plnými čtyřmi poli zdroje. Ten má vlastní výběr známých senzorů, kalibrací, preference a informačního rozporu. Pokud při DB aktualizaci nevybere senzor, ale mapovaná řada není prázdná, bloc použije její poslední hodnotu. U prázdné emise ponechá dřívější `currentGlucose`, zónu a popisek zdroje, zatímco graf bude prázdný a `hasAnyData=false`. Staré číslo a absence nových grafových dat tedy mohou ve stavu existovat současně.

Živý Libre push má další vlastní bránu. Preferuje-li uživatel jinou rodinu a její poslední cache hodnota je nejvýše 15 minut stará podle přesného `Duration`, handler se vrátí. Jinak Libre přepíše hlavní hodnotu a přiřadí zdroj `libre_api`. V tomto handleru se stáří příchozího reading neposuzuje a `isDataStale` je přímo false; skutečné stáří přepočítá další DB aktualizace nebo tick.

Rychlost pro korekční upozornění je další samostatná série: bloc vybere nekalibrační body rodiny zvolené selektorem, seřadí je od nejnovějšího a předá nejvýše 40 bodů do `trendRateForAlarm`. Výstup má jednotku mmol/l/min a může být null. Funkce sdílí trendový helper s alarmovou cestou, ale sama alarm nevyhodnocuje ani neposílá. [Společný centroidový výpočet a fallback](../medicina/cgm-rychlost.md) zůstává autoritou vzorce.

<a id="posledni-znama-hodnota"></a>
### Poslední známá hodnota po synchronizaci (N4)

V současném kódu repozitáře (revize `b683d6af`, [nevydáno](../zmeny/vydani.md#run5-nenasazeno)) se záložní hodnota z úvodního čtení po každém doběhnutém syncu znovu porovná s nejnovějším nesmazaným řádkem v telefonu. Nahradí se jen tehdy, když je řádek novější než zobrazená hodnota a leží mimo okno grafu; v okně rozhoduje DB handler s prioritou zdroje. Řeší to stav po přihlášení: první sync stahuje historii od nejstarších záznamů, a byla-li i nejnovější hodnota starší než okno grafu, Přehled do restartu ukazoval stáří nejstaršího staženého kusu („před 33 dny“). Vydané APK 1.41.0+55 záložní hodnotu čte jen jednou při startu.

Nahrazená hodnota je vždy starší než okno grafu (nejméně 3 h), takže karta místo čísla ukáže panel stáří. Změnit se může text stáří a zdroje a to, zda Přehled nabídne kartu léčby hypoglykémie, která reaguje na hodnotu pod 4,0 bez ohledu na stáří. Výběr nepoužívá prioritu senzoru a nevyřazuje kalibrační ani ruční řádky, stejně jako úvodní záložní čtení. Alarmy, IOB ani výpočet dávky tento stav nečtou. Konec syncu, který doběhne před přihlášením odběru, se nezachytí; hodnota se pak dorovná až po dalším syncu. [Přesný postup](../reference/mobile/dashboard-bloc.md#symbol-5bc6fddcd71eda2c).

## Duální readout a přesné meze vizuálního stáří

Pro duální readout `_computePerSourceLatest` seskupí řádky podle registru rodin. Neznámý raw řetězec se stane vlastní rodinou a prázdný se přeskočí. Funkce sama nefiltruje kalibrace ani ruční řádky. V každé rodině zůstane první bod při rovnosti nejnovějšího timestamp; trend rodiny se počítá z celé její řady v původním pořadí. Známé rodiny řadí podle katalogu; více neznámých rodin má stejný rank a comparator neurčuje jejich vzájemné pořadí.

Cache `_perSourceLatest` zůstává mimo stav v nevyfiltrovaném tvaru. `_freshFrom` ji přefiltruje podle `now.difference(timestamp).inMinutes<=15`, takže přijme i 15 min 59 s a budoucí timestamp. Hlavní `_isDataStale` vrací true pro null a jinak při **více než 15celých minutách**: měření 15 min 59 s ještě není staré,16 minut už ano. Tato vizuální hranice se neshoduje do poslední sekundy s přesným 15minutovým `Duration` používaným pro prioritu senzoru. Zde jde o technický popis prezentace, ne odborně potvrzený práh použitelnosti dat.

Minutový tick přepočítá pouze `isDataStale` a čerstvou podmnožinu cache. Emitne při změně tohoto boolu nebo zdroje/timestamp/hodnoty na stejných indexech seznamu. `trend` při porovnání nečte. Tick neposouvá graf, znovu nepočítá TIR/statistiky a nevytváří nový DB dotaz.

## Změna období a nastavení jsou dvě různé operace

`DashboardPeriodChanged(hours)` nejprve emitne vybrané hodiny, poté awaituje jejich uložení, potom awaituje zrušení dosavadního CGM subscription a založí nový `watchLastHours(hours)`. Hodiny sám nevaliduje; obrazovka nabízí 3/12/24 h. Selhání zápisu může ponechat změněný stav se starým odběrem. Při více rychlých událostech žádná lokální fronta/generace nevylučuje překryv async kroků; row event nenese období, ke kterému patřil.

`DashboardSettingsUpdated` načte lokální cíle, hodiny a vyhlazování a přepočítá zónu současné hodnoty. Samotný TIR/statistiky nepřepočítá a při změně savedHours nezaloží nový DB subscription. Doplňuje profilový `target_postmeal` přes `getProfile().timeout(const Duration(seconds:5))`; při nenulovém profilu s null cílem použije clear flag, při chybě/null profilu starý cíl ponechá. Neobnovuje zde z backendu hlavní cíle a termín kontroly. Při změně preference provede krátký arbitrážní dotaz a okamžitý reselect; prázdný výběr starou hodnotu nemaže.

Veřejné `reloadCgmPreference` z karty priority pouze zkontroluje rozdíl a přidá settings event. Samo preference pole nepřepisuje, aby následný handler změnu rozpoznal. Dokončení jeho Future neznamená, že již skončil následný settings handler. Reálný `CgmSourcePreference.load` při chybě vrací defaults, takže chybu čtení nelze ve volajícím odlišit od načtené volby latest.

## IOB a průběžné zmenšování odhadu

Reaktivní IOB a značky dávky mají různé odběry. IOB okno je odvozené z `IobCalculator.oknoMin`, nejméně 300 minut a případně delší podle aktivních DIA. Při změně parametrů notifier `zmenaParametru` vyvolá výměnu odběru. Starý cancel je unawaited a nový subscribe začne ihned; krátký překryv emisí není lokálně vyloučen. Callback po uzavření blocu nic nepřidá.

Každých 5 minut navíc proběhne nové `getRecentForIob()` a výpočet i bez nové dávky. Async callback timer sám nečeká, takže se pomalé dotazy mohou překrýt; po await se ale kontroluje `isClosed`. `_iobUdalost` přenese číslo v U spolu s `parametryNenactene=!IobCalculator.parametryNactene`. Nula a dostupnost účtových parametrů zůstávají dvěma odlišnými informacemi. [Existující IOB model, cache a filtry](iob-mobil.md) jsou společným výpočtovým popisem; zde nevzniká jiná dávkovací matematika.

## Timery a pauza

| Časovač | Interval a práce | Při `paused` |
|---|---|---|
| `_iobRefreshTimer` |5 min: nový DB dotaz a odhad IOB | Zůstává přihlášený. |
| `_garminCIQTimer` |5 min: request Garmin CIQ | Cancel a reference null. |
| `_staleTimer` |1 min: stáří, source check, kontrola priority | Zůstává přihlášený. |
| `_serverSyncTimer` |5 min: debounce a sync request | Cancel a reference null. |

Při návratu se hned přidá Garmin request, zkusí `_maybeServerSync` a přidá source check. Přes `??=` se obnoví chybějící dva síťové timery. Opakovaný `resumed` nezaloží další timer při nenull referenci, ale znovu provede okamžité požadavky. Již běžící HTTP nebo sync Future pauza neruší. Tato pauza se váže na lifecycle celé aplikace, ne automaticky na každé přepnutí spodní záložky. Nezastavuje background monitor ani alarmovou službu.

Dvacetisekundová brána syncu čte **poslední pokus**, nikoli poslední úspěch. Přesně 20 sekund už povolí nový pokus; záporný rozdíl budoucí značky se považuje za čerstvý. Helper nevlastní mutex, spolehlivou ochranu souběhu/offline a účtové generace poskytuje volaný SyncService.

## Garmin, Health Connect a zachování dřívějších hodnot

Garmin handler volá `GET /api/v1/garmin-ciq/latest`. Nenulovou mapu parsuje přes `GarminCIQData.fromJson` a emituje přímo, bez `DashboardGarminCIQUpdated`.404 ignoruje; ostatní síťové nebo parsovací chyby vypíše diagnosticky. Při null/404/chybě starý snapshot nemaže a nemá vlastní in-flight guard. Timer request může přibýt během dřívějšího běhu. [Kontrakt modelu a stáří jednotlivých Garmin metrik](garmin-hc-modely.md).

Registrovaný handler `DashboardGarminCIQUpdated` přes `copyWith` rovněž neumí snapshot smazat null hodnotou. Při hledání lib nebyl nalezen producent tohoto eventu mimo definici/handler. Stejně tak `DashboardRefreshRequested` zůstává registrovanou obsluhou bez nalezeného UI producenta: dělá pouze Libre `fetchAndSaveHistory` při obou připojovacích příznacích true. Skutečné klepnutí na indikátor syncu v `DashboardPage` volá `getIt<SyncService>().sync()` přímo.

HR načítání vytvoří `HealthConnectService`, ověří oprávnění, vezme neprázdnou cache nebo zkusí `fetchTodayData`. Ve vlastním těle nekontroluje stáří cache. Prázdný/null výsledek nezruší starý HR timeline. Celá volitelná větev chyby tiše zachytí a není průběžným dashboardovým pollerem.

Nullable kopírování má význam i pro termín kontroly: `DashboardState.copyWith` používá `nextAppointmentAt ?? this.nextAppointmentAt` bez clear flagu. Null profilový termín při prvním startu vychází z výchozího null, ale pro již naplněný stav není tato kopie obecnou operací smazání. Nelze převzít komentář o vyčištění karty jako univerzálně platný kontrakt opakované inicializace. Stavová třída není v tomto bloku nově dokumentovaným zdrojem, její tělo však bylo přečteno pro skutečný dopad blocu.

## Varovný pruh a jeho navigace

Pořadí detektoru má již samostatnou [kartu textů a pruhu](cgm-pruh-a-oznameni.md). Detektor reloadne prefs a v pořadí upřednostní reset trezoru, nepoužitelný backend token, selhání Dexcom loginu a větev bez živého telefonního zdroje. Ta zapíše `cgmNoLiveSourceAt` **jen pokud dosud chybí**, takže zachová počátek souvislého výpadku pro desetiminutovou hysterézi ID 41; sestaví text podle nedávného měření a vrátí se dříve než pozdější kontroly background cyklů a oprávnění. Se živým zdrojem marker odstraní; potom může kontrolovat ticho FGS/WM a oprávnění notifikací. Čas popředí se do posledního background cyklu nezahrnuje. [Current R‑1 kontrakt](mobilni-ochrany-r1-md.md#r-1-stavovy-automat-id-41) odděluje banner, rozhodnutí helperu a skutečné systémové doručení.

`_onCgmSourceCheck` emituje jen při změně textu. Null může být výsledkem žádného nálezu i potlačené chyby detektoru; může proto vymazat předchozí pruh. Absence pruhu není důkaz úplné kontroly všech podmínek. Navigace používá přesnou shodu dvou konstantních českých zpráv pro `/relogin`, všechny ostatní texty vedou na `/sensor`. Po návratu banner znovu požádá o source check, pokud původní bloc ještě není zavřený. [Stávající reference navigace a návratu](../reference/mobile/prihlaseni-navaznosti.md).

## Účet, souběh a ukončení

Vlastní bloc nemá `userId`, `AccountScope.currentGeneration` ani označení snapshotu obdobím/účtem. Místní query pro použité CGM, jídelní a dávkové proudy filtrují smazání a čas/limit, nikoli účet. Tato kapitola proto neprohlašuje samotný bloc nebo DAO query za izolaci dat účtu. Životnost DI/databáze a účtové čištění se musí hodnotit ve [společném účtovém průchodu](prihlaseni-mobilu.md); SyncService má vlastní generaci jen pro svůj běh.

Dvojí `Started` není obecně idempotentní. Před novým přihlášením většiny odběrů a timerů neprovede cancel těch starých a jejich reference přepíše. IOB výměna a remove/add listeneru parametrů mají zvláštní ochranu, kterou nelze přenést na všechny ostatní zdroje. Běžný producent `DashboardPage` přidává Started po vytvoření jednou; toto je vlastnost veřejné obsluhy opakované události, nikoli doložený incident.

`close` odstraní listener parametrů, zavolá cancel u všech osmi evidovaných odběrů a čtyř timerů a vrátí `super.close()`. Futures jednotlivých subscription cancel neawaituje; neukončuje sdílené služby ani již běžící síťové/HR operace. Některé pozdní větve mají isClosed kontrolu, většina přímých listen/timer callbacků ji nemá. Ze statického čtení nelze vydávat časové závody nebo pozdní emit za reprodukovanou chybu na telefonu.

**Návrhové ID modulu:** `MOD-DASHBOARD-BLOC`. **Stav dokumentu:** statická významová reference přijatá po nezávislém přezkumu a přesné korekci názvu jednoho volajícího callbacku. **Důkazy běhu:** pouze úzký analyzer a dokumentační kontroly; žádný nový aplikační test. Klinická vhodnost, uživatelský průchod, životní cyklus na zařízení a konkrétní nasazení tímto blokem nejsou ověřeny.
