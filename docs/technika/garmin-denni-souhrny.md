# Garmin: denní souhrny, historie a cloudová kompatibilita

[Technická dokumentace](README.md) · [Přenos CIQ](garmin-ciq-prenos.md) · [Datový slovník](data/integrace.md) · [API Garmin](../api/operace/garmin.md) · [Reference 52 definic](../reference/backend/garmin-denni-souhrny.md)

GlucoBite uchovává dva odlišné druhy denního podkladu Garminu. Cloudové připojení má jediný průběžně přepisovaný snapshot v garmin_connections. Historická tabulka garmin_daily_data obsahuje řádek pro každý účet a datum; plní ji agregace dat widgetu, přímý push klienta a kompatibilní cloudový backfill. Název „Garmin“ u hodnoty proto sám neříká, ze které cesty pochází nebo jak byla vypočtena.

Současný uživatelský postup připojuje [widget kódem z hodinek](../uzivatel/garmin-parovani.md). Cloudový login e-mailem a heslem zůstává registrovaný v backendu jako kompatibilní možnost. Staré komentáře popisují potíže SSO od března 2026; dokumentační práce neprovedla nové přihlášení, a proto z nich nevyvozuje ověřený současný stav celého poskytovatele. Existence obsluhy API není důkaz, že cloudová cesta pro konkrétní účet právě funguje.

## Která operace odpovídá na kterou otázku

| Operace pod /api/v1/garmin | Co skutečně dělá |
|---|---|
| POST /connect | Pokusí se přihlásit cloudový účet a uložit šifrovanou relaci |
| DELETE /disconnect | Deaktivuje cloudovou vazbu a vymaže její token; neodvolává CIQ přístup |
| GET /status | Čte uloženou aktivitu vazby, e-mail, last_sync a cooldown |
| GET /today | Čte jediný cloudový snapshot; nestahuje nové údaje |
| POST /sync | Stáhne nový cloudový snapshot, ne historickou tabulku |
| GET /backfill/status | Spočítá dny s alespoň jednou metrikou v historii; nevolá Garmin |
| POST /backfill | Zkusí chybějící historické dny, maximálně 60 pokusů na volání |
| POST /aggregate-daily | Přepočte uložené vzorky CIQ do denních hodnot pomocí SQL |
| POST /push-data | Sloučí denní podklad poslaný klientem |
| GET /daily-data | Vrátí řádek historie s nejvyšším datem, nikoli nutně dnešek |

Všechny tyto operace používají uživatelské přihlášení. Connect, sync, backfill, aggregate-daily a push-data mají také závislost souhlasu third_party_integrations. Její skutečné vynucování závisí na consent_enforced; samotná registrace dependency není důkaz zapnuté brány. Disconnect a čtení touto mutační bránou nejsou uzavřené. Skutečná hodnota tajné konfigurace ani nasazeného prostředí se v této kontrole nečetla.

Osm operací používajících GarminService zároveň závisí na nastaveném klíči settings.cred_encryption_key, a to i čistě čtecí status/today/backfill-status nebo SQL agregace bez cloudového přihlášení. Prázdný klíč zastaví konstrukci služby odpovědí 500. Push-data a daily-data pracují s DB přímo. Historické označení GARMIN_ENCRYPTION_KEY v komentáři služby není platným názvem čteného konfiguračního pole.

## Cloudová relace a omezení pokusů

Connect odmítne již aktivní spojení. Heslo předá klientovi jen při získání relace; do modelu ukládá e-mail a Fernetem šifrovaný JSON garth_session. Úspěšné opětovné připojení neaktivního řádku změní e-mail/relaci, aktivuje jej a vymaže uložený cooldown. Tato část nepřepisuje historii denních hodnot.

Synchronní login a souhrnné stahování jsou volané přes asyncio.to_thread. Dlouhý cloudový požadavek tak má běžet mimo hlavní asynchronní smyčku; izolovaný nosič ověřoval předání volání s okamžitou náhradou, nikoli skutečné vláknové plánování či latenci poskytovatele.

Auth chyba se převádí na BAD_CREDENTIALS nebo GARMIN_AUTH_FAILED podle fáze. Rate limit 429 ukládá odklad zpravidla 24 hodin; další požadavek kontroluje rate_limited_until>now. Rovnost je již po odkladu. U GarthHTTPError implementace hledá textové výskyty 429/401/403, nikoli nezávisle parsovaný HTTP status.

Cooldown se ukládá jen do existujícího řádku spojení. Při úplně prvním neúspěšném loginu žádný řádek ještě vzniknout nemusí, takže odpověď RATE_LIMITED:86400 není zároveň důkaz trvale zapsaného odkladu pro tento účet. Nový skutečný login ani odklad nebyly při dokumentaci vyvolány.

API connect používá 409 pro již připojený účet, 401 pro BAD_CREDENTIALS, 503 pro RATE_LIMITED s Retry-After a podrobnostmi zbývajících sekund, 502 pro nedostupný cloud či ostatní mapované chyby. Starý deklarovaný popis „neplatné údaje 400“ neodpovídá vykonávané větvi. Po úspěšném loginu může ještě selhat export relace, šifrování nebo commit.

Disconnect zneaktivní řádek a vyprázdní uložený token. Neodstraňuje e-mail, starý snapshot, cooldown ani denní historii a nezruší tokeny hodinek. Opakování i chybějící vazba mají v routeru stejnou 204. Úspěch této operace proto není odpojením widgetu.

## Sedm cloudových čtení a význam cache

Parser postupně volá kroky, Body Battery, stres, spánek, SpO₂, klidový tep a souhrn tepu. Podporuje různé tvary odpovědí. U kroků ze seznamu používá poslední položku; u slovníku totalSteps. Body Battery ze seznamu sčítá charged/drained a vybírá nejvyšší/nejnižší úroveň. U seznamového stresu počítá průměr jen kladných hodnot. SpO₂ ze seznamu zprůměruje bodově a zaokrouhlí na desetinu.

Některé větve používají pravdivost nebo `a or b`, takže číselná nula může být zaměněna za chybění. Izolovaná nula u seznamového Body Battery a slovníkového overallStressLevel skončila prázdnou hodnotou. Význam nul v této kompatibilní parserové cestě proto není totožný s batch příjmem, který nulu u příslušných metrik přijímá.

Pole avg_heart_rate má zavádějící zdroj: současný parser jej naplňuje klíčem restingHeartRate z get_heart_rates. Neprovádí průměr všech tepových měření. Při jiném výsledku specializovaného čtení RHR tak mohou resting a avg mít dvě různé hodnoty klidového tepu. Tato implementační odchylka je doložená jako FIND-D3-595; příručka hodnotu nevydává za denní průměr.

Běžnou výjimku jedné skupiny parser spočítá do _failed_metrics a ostatní skupiny pokračují. Auth/429 okamžitě propouští. Prázdná, ale úspěšná odpověď počet selhání nezvyšuje. Až sedm výjimek vede ve fetch_today k odmítnutí přepisu starého snapshotu. Částečný nebo úplně prázdný úspěch naproti tomu může staré hodnoty přepsat na null a posunout last_sync.

Fetch_today určí dnešní kalendářní den podle zóny pacienta. Pro běžné metriky předá dnešní datum a pro spánek včerejší. Historický backfill předává pro metriky i spánek stejný historický den. To jsou přesné argumenty aplikace; jejich označení za konkrétní noc poskytovatele nebylo novým cloudovým přenosem ověřeno.

**Get_cached neověřuje stáří.** Vrací uložená čísla, jejich skutečný last_sync a jako date vypočítá dnešní datum pacienta. Dva dny starý snapshot proto může mít dnešní obálku. Nález FIND-D3-593 dokládá tento průchod s umělými daty. /today znamená název endpointu a jeho obálky, ne potvrzení čerstvých dnešních měření. /status connected=true obdobně znamená aktivní uloženou vazbu, ne právě úspěšný login.

## Historické doplnění a pokrytí

Backfill postupuje od včerejška dozadu v okně [dnes−days,dnes). Router days ořezává na 1–365, výchozí backfill má 90, stav pokrytí 365. Nejde o odmítnutí hodnot mimo rozsah; například 500 se stane 365. Přímá metoda služby ořez sama nedělá.

Den je pokrytý a při backfillu přeskočený, pokud má alespoň jednu neprázdnou hodnotu z registru 19 metrik. Patří sem i nula kroků a data z CIQ agregace. Samotný step_goal do tohoto registru nepatří. „Pokryto“ tedy není kompletní den, všechna zdravotní data ani garantovaný spánek. Již částečně pokrytý den se běžným backfillem automaticky nedoplní o ostatní chybějící metriky.

| Pole výsledku backfillu | Přesný význam |
|---|---|
| fetched | Dny předané upsertu; může zahrnout i prázdný úspěšný souhrn |
| skipped | Dny rozpoznané jako již pokryté |
| attempts | Pokusy o cloudové čtení nového/nepokrytého dne, včetně chyb |
| failed_days | Dny, u kterých parser zachytil všech sedm dílčích výjimek; není počet všech možných výjimek |
| rate_limited | Běh zastaven rozpoznaným 429 |
| auth_failed | Běh zastaven rozpoznanou chybou přístupu |
| truncated | Před dalším nepokrytým dnem již dosažen strop pokusů |
| days_requested | Skutečně předaný počet dní po routerovém ořezu |
| max_fetch_per_call | 60; limit pokusů, přes starší název pole |

Po úspěšném dni a po dni se sedmi dílčími chybami je pauza jednu sekundu. Některé obecné výjimky pokračují bez této pauzy i bez zvýšení failed_days. Po 60 pokusech se další chybějící den již nečte. Již pokryté dny se do limitu nepočítají. Pokud po dosažení limitu nezbývá žádný další nepokrytý den, truncated nemusí být true.

Prázdný úspěšný souhrn se může zapsat a započítat do fetched, ale stav pokrytí takový řádek neuzná a další běh jej zkusí znovu. HTTP 200 s rate_limited/auth_failed/truncated není dokončení celé historie. Kontrola s umělým výpadkem všech metrik doložila zastavení na 60 pokusech, nikoli 90 pokusech podle rozsahu.

Upsert denního souhrnu přepisuje jen hodnoty odlišné od None, tedy i číselnou nulu. Nový řádek má source backend_backfill; existující source se nemění. Nezapisuje všechny snapshotové hodnoty — například charged/drained, awake_seconds a avg_heart_rate nemají v této mapě odpovídající cíl. SELECT následovaný případným INSERT není samo o sobě atomickým řešením paralelního vložení stejného dne; chrání jej ještě unikátní klíč a transakční chování DB.

## Jak se vzorky CIQ mění na denní čísla

Agregace vychází z místního dne pacienta přes společný resolver zóny. Zdrojový výraz je timezone(tz,timestamp) převedený na date. Fallback a jeho původ určuje resolver; základní chování bez použitelné zóny je Europe/Prague. Čas vzorku určuje den, serverový created_at rozhoduje, které dny je potřeba znovu spočítat.

| Denní pole | Zdroj a skutečný výpočet |
|---|---|
| steps | Maximum neprázdných kroků kompatibilní tabulky |
| avg_stress / max_stress | Průměr / maximum pouze stresu >0; nuly se nezapočítají |
| body_battery_high / low | Maximum / minimum neprázdných hodnot, včetně nuly |
| resting_heart_rate | Zaokrouhlený průměr přijaté metriky resting_heart_rate; vstup je již Garminův sedmidenní průměr |
| calories / floors_climbed | Maximum denního čítače raw samples |
| active_minutes / distance_meters | Maximum příslušného čítače raw samples |
| avg_respiration_rate / min_respiration_rate | Bodový průměr zaokrouhlený na desetinu / minimum |
| avg_spo2 / min_spo2 | Bodový průměr na desetinu / minimum |
| spo2_measurements | Počet raw SpO₂ řádků; nulový počet se mění na null |

Agregace neodvozuje klidový tep z minima okamžitého tepu. Kumulativní čítače nesčítá ani neprůměruje. Dvě tabulky spojuje FULL OUTER JOIN podle dne, takže den s pouhou respirací či SpO₂ může vytvořit denní řádek bez kompatibilních metrik.

Agregace sdružuje celý účet, nikoli konkrétní instalaci. Raw průměry a počty proto mohou zahrnout více zařízení. Bodový průměr není automaticky časově vážený a závisí na hustotě přijatých bodů. Stres 0, který batch platně přijal, je při tomto denním výpočtu ignorován. Minima respirace/SpO₂ jsou minima dostupných vzorků; samotný výpočet nepředstavuje diagnózu nebo klinicky ověřený screening. Klinicky formulované komentáře zdroje nejsou převzaty jako potvrzené vlastnosti produktu.

Při konfliktu dne se nové neprázdné agregáty přepíší, null zachová existující číslo. Spánek a jiná neuváděná pole zůstanou. Source existujícího řádku se nemění: jeden řádek může obsahovat smíšený původ hodnot, který jediný source nepopisuje po jednotlivých polích. Nový agregovaný řádek má source ciq_aggregate.

Historie před opravou z 27. srpna může obsahovat staré minimum tepu v resting_heart_rate. Nová agregace bez dostupného raw RHR tuto hodnotu přes COALESCE nesmaže. Časový zlom definice proto nelze vykládat jako fyziologickou změnu člověka. Nové zdroje a období musí být při čtení dlouhodobé řady rozlišené.

## Inkrementální režim, časové okno a plný přepočet

Výchozí režim bez days a bez full čte watermark. Bez značky projde celou historii. Se značkou vyhledá řádky s created_at větším než watermark v obou vstupních tabulkách, zjistí nejnižší/nejvyšší místní den a přepočte celé toto rozmezí, včetně případných prostředních dní bez nových bodů. Značka se posune na nejvyšší created_at obou tabulek minus deset minut. Rezerva pomáhá později commitnutým vložením, není důkazem pokrytí libovolně dlouho otevřené transakce.

Created_at znamená vložení, nikoli každou pozdější změnu kompatibilního řádku. Aktualizace staršího záznamu bez změny created_at nemusí po překročení rezervy sama otevřít jeho den pro nový inkrementální přepočet. Obdobně změna časové zóny není novým vzorkem a samotná značka neprokazuje, že se starší dny přeskupily podle nové zóny.

Při explicitním days=N se filtruje timestamp>=now−N dní. To je klouzavé časové okno, nikoli N celých místních kalendářních dní. První den může být jen částečný, a jeho neprázdné agregáty přesto přepíšou denní řádek. Router neomezuje záporné nebo extrémní N; záporné N vytváří hranici v budoucnosti. V běžném režimu days se watermark nemění.

Full=true bez days přepočte celou historii a nastaví novou značku. **Kombinace full=true a days=N však použije omezené okno pro výpočet a zároveň nastaví značku podle celého úložiště.** Nosič doložil původní rozhodovací větev, předané SQL parametry a zápis značky (FIND-D3-594); vlastní PostgreSQL agregace se nespouštěla. Kombinaci proto nelze popsat jako úplný přepočet historie. V provozním postupu se plný režim uvádí bez současného days.

Days_written je rowcount příkazu, může zahrnovat aktualizované dny a není počtem nových vstupních vzorků. Při inkrementálním „nic nového“ se vrací pouze days_written=0 a scope, bez tz/tz_source a bez commitu; klient má tato pole považovat za variantní. Hlavní provozní úloha wearables_sync volá tuto SQL agregaci; metoda cloudového sync_all_users není totožná úloha.

## Přímý push a nejnovější den

Push-data má samostatný model FiniteFloatModel, který odmítá NaN/Infinity u avg_spo2. Datum je ale obyčejný string, teprve handler volá date.fromisoformat. Neplatný text může vyvolat neobslouženou ValueError místo validační 422 (FIND-D3-596). Nosič tento průchod doložil bez spuštění HTTP vrstvy.

Int metriky zde nemají rozsahy batch a datum nemá omezení na minulost. Umělý budoucí den se zápornými kroky proto prošel původním schématem i zápisem do RAM tabulky. /daily-data řadí datum sestupně bez hranice dnes, takže takový řádek může být „nejnovější“. Jde o chování rozhraní, nikoli doporučený uživatelský vstup.

Při aktualizaci se null pole vynechají. Source má ale default flutter_direct a není null, takže i požadavek bez explicitního source může přepsat dosavadní označení řádku. Tento údaj není nezměnitelnou auditní stopou původu všech jeho hodnot.

Rozšířený výstup daily-data umí respiraci, minimum/počet SpO₂, patra, aktivní minuty a vzdálenost. Push model tato rozšířená pole neobsahuje; standardní Pydantic extra je ignoruje. Agregace je umí naplnit z CIQ. Staré komentáře „widget aktivní minuty a vzdálenost neposílá“ jsou překonané: současný GlucoBiteSamples._addDaily obě metriky vytváří podle dostupnosti API zařízení.

## Chronologie a ověření

Starší opravy srpna přidaly jedinečnost vstupů, watermark a omezený backfill. Dne 27. srpna následoval skutečný Garmin RHR a rozšíření denních metrik. Zářijové změny přešly na zónu pacienta a rozlišily auth/429 od dílčích chyb. Nejpozdější přezkoumaná delta b1312424 z 29. září opravuje strop backfillu podle pokusů a definici pokrytí jen dny s daty. Současný návod používá tento stav; starší text „60 úspěšně stažených dní“ není platným limitem.

Doloženo je 52 definic služby/routeru/schémat a 94/94 izolovaných kontrol. Původní ORM připojení, denních dat a značky byly připraveny v SQLite v paměti. Fernet používal nově vytvořený syntetický klíč. Cloudový klient a jeho chybové typy, časová zóna, to_thread/sleep a uživatel byly výslovné náhrady. Agregační PostgreSQL SQL bylo přesně zachyceno a jeho větvení ověřeno, ale vlastní matematika SQL nebyla na PostgreSQL vykonána.

První nosič měl u neplatného syntetického klíče příliš konkrétní očekávání obecné třídy Error. Použitá knihovna vrací ValueError; opraveno očekávání nosiče, první výsledek 93/94 zachován a do součtů se počítá jen konečných 94/94. Skutečný klíč, heslo, relace, DB, pacientský účet, zařízení nebo poskytovatel nebyly použity ani změněny. [Platnost vydání](../zmeny/vydani.md).
