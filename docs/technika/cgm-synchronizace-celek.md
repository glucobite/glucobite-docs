# Celá synchronizace CGM na pozadí

**Listopadový rozsah:** Původní úplný průchod má datovaný posudek níže. [Doplněk z 5. 11. 2026](#cgm-plan-cesty-20261105) dokládá pouze čistý plánovací helper, malou vnořenou Dexcom funkci a nový diagnostický příznak ve vymezených místech volání. Celá současná služba tím nově posouzena nebyla.

[Životní cyklus](cgm-zivotni-cyklus.md) · [Přenos a okna](cgm-prenos-a-okna.md) · [Alarmové řady](cgm-alarm-adaptery.md) · [Navazující upozornění](cgm-navazujici-upozorneni.md) · [Karty implementace](../reference/mobile/cgm-synchronizace-celek.md)

BackgroundCgmService._bgSyncCGM propojuje několik samostatných úloh: technickou rezervaci běhu, časované připomínky, přístup k serveru, získání CGM, posouzení vybraných alarmových řad, informační upozornění, případný push a závěrečnou diagnostiku. Nejde o jednu transakci. Úspěšný krok nevrací již provedené účinky, když selže pozdější část.

Tato kapitola vysvětluje pořadí celého těla ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), která mají tělo této metody shodné se současným kódem repozitáře i s vydaným APK 1.44.0+58. Vydané APK 1.41.0+55 ještě nemělo části označené „od R1-C“ (přímé čtení Dexcom Share, `488b56866`). [Změny proti revizi z 19. října](#zmeny-tela) jsou shrnuté níže. Přesné algoritmy výběru senzoru, trendu, prahů a jednotlivých výpočtů mají vlastní karty. Zdejší izolované vykonání používá jejich výslovné náhradní poskytovatele a nepotvrzuje tím klinickou správnost nebo skutečné doručení na telefonu.

## Fáze průchodu

| Fáze | Hlavní práce | Co ještě není potvrzené |
|---|---|---|
| 1 | Získání a reload předvoleb, pokus o lease | Žádné měření, alarm ani dokončený cyklus |
| 2 | Marker skutečného pokusu; dávka, zásoby a fronta | Tyto kroky mohou proběhnout i bez následného CGM přístupu |
| 3 | Adresa serveru, backendový token a případná jedna obnova; krok Syai, příznak živého zdroje, kontrola odpojeného zdroje a brána bez tokenu | Samotný nenull token není potvrzením platné session; bez tokenu se čte jen lokální zdroj |
| 4 | Přímé LLU, nebo bez LLU nejdřív přímý Dexcom Share a potom serverový pull; s tokenem případně serverová záloha a doplnění pro alarm; měření Syai; kontrola změny účtu | Přijatá série může obsahovat stará měření |
| 5 | Výběr alarmových cílů, trend a volání prahového evaluátoru | Zavolání evaluátoru není totéž co vydání alarmu |
| 6 | Informace o náhradním zdroji a pokus o nastavení watchdogu | Pojistka má vlastní brány a není důkaz čerstvé řady |
| 7 | Rizikové skóre, predikce, kontroly po jídle, noční vzorec a wearable informace | Každá podvětev má vlastní dostupnost a omezení |
| 8 | Serverová cesta zaznamená aktivitu; přímá LLU cesta vybere a pošle body; push měření Syai; značka doběhnutí lease | Úspěšný HTTP status není potvrzení každé položky |
| 9 | Závěrečný flush diagnostiky a tepu | Předčasné return se sem nedostanou |

Celé tělo nemá vlastní kontrolu bgcgm_enabled. Zapnutí kontrolují jeho běžné vstupní cesty a samostatné navazující helpery podle své odpovědnosti. Přímé vyvolání této metody proto nelze chápat jako novou úplnou autorizační bránu monitorování. [Životní cyklus](cgm-zivotni-cyklus.md#wm) popisuje také hranici kontrol před reloadem ve WorkManageru.

<a id="lease"></a>
## Rezervace běhu na 120 sekund

**Pravidlo `CALC-CGM-SYNC-LEASE`** používá klíče bg_sync_lease_until, bg_sync_lease_owner a bg_sync_lease_hotovo. Po prvním reloadu rozhodne [`smiVzitLease`](../reference/mobile/cgm-synchronizace-celek.md#symbol-263811d119463d23). Při teď ≥ expirace smí každý běh zkusit novou rezervaci. Platnou lease (teď < expirace) smí převzít jen průchod vyvolaný podnětem Syai, a to jen tehdy, když je uložený vlastník neprázdný a shoduje se se značkou doběhnutí. Jinak se průchod ihned vrátí. Podnět Syai metoda přečte a vynuluje na vstupu ještě před prvním čekáním, takže patří jen tomuto volání.

Vlastník obsahuje označení cesty, mikrosekundový čas a per-isolate pořadové číslo. Metoda nejprve zapíše novou expiraci teď + 120 sekund, potom vlastníka a znovu reloadne prefs. Ustoupí pouze při současném splnění obou podmínek: vlastník není null a je cizí; načtená expirace je přísně pozdější než její právě zapsaná expirace. Cizí vlastník se stejnou či starší expirací sám nestačí. Chyba tohoto ověřovacího reloadu dovolí pokračovat.

Teprve po této bráně nastaví _lastBgSyncAttempt a zkusí zapsat UTC marker pokusu. Vstup odmítnutý už obsazenou lease tak nevypadá jako provedený fetch. Jednotlivé zápisy nejsou atomický compare-and-set. Lease se na konci výslovně neuvolňuje ani neprodlužuje. Vnitřní finally po získání lease, tedy i po předčasném návratu nebo výjimce, reloadne předvolby a zapíše vlastníka do bg_sync_lease_hotovo, pokud lease stále patří tomuto běhu. Chyba tohoto zápisu se potlačí a lease pak jen vyprší. U podnětu Syai zvýší počitadlo doběhnutých průchodů, podle kterého hlídač fronty pozná proběhlý cyklus ([`_bgSyncCGMZPodnetuSyai`](../reference/mobile/cgm-synchronizace-celek.md#symbol-d1c0907507befccc)). Doběhnutý zde znamená i předčasný návrat nebo výjimku po získání lease, nikoli vyhodnocený alarm; popis hlídače je v kapitole [Syai v telefonu](syai-prijem-a-fronta.md).

**Omezení FIND-D3-684:** 120 sekund není lhůta celého průchodu a metoda lease během čekání neprodlužuje. Už samotných až 20 po sobě jdoucích post-meal ACK čekání s osmisekundovým timeoutem může trvat 160 sekund, ještě bez ostatních požadavků. Komentářové tvrzení, že TTL překračuje nejdelší cyklus, proto není horní mez doložená implementací.

Dva doplňkové syntetické případy ponechaly první původní průchod čekat na ACK, posunuly pouze řízené logické hodiny o 121 sekund a spustily druhý původní průchod. Ten prošel rezervací, zatímco první ještě čekal. Nešlo o skutečně měřených 121 sekund, skutečnou síť, dva nativní isolaty ani měření četnosti závodu. Výsledek přesně vymezuje vztah délky rezervace a životnosti operace; neopravňuje slibovat výlučný běh za všech okolností.

<a id="predcasne-navraty"></a>
## Připomínky, přístup a předčasný návrat

**Pravidlo `CALC-CGM-SYNC-STAGE-REACHABILITY`** odděluje pokus o cyklus od dosažení jeho dalších fází. Po získání lease proběhnou tři samostatně chráněné úlohy: denní připomínka dávky, hlídání zásob a splatná notifikační fronta. Kontrola odpojeného CGM zdroje (id 41) má vlastní catch, ale běží až po načtení přístupu, kroku Syai a příznaku živého zdroje, stále před návraty kvůli chybějícímu přístupu nebo datům. Chyba jedné úlohy nezastaví další. Jejich provedení před přihlášením neznamená, že následně proběhly glukózové alarmy.

Pak se načtou LLU zrcadla, adresa serveru ze zrcadla pro izolát a klíč účtu na začátku průchodu. Před čtením backendového přístupu se vynuluje _secureReadFault. Při neznámé adrese se token nečte; zapíše se chyba a trvalý marker `no_server_configured`. Při null tokenu se zkusí jedna obnova, která vrací i typ výsledku: úspěch, chybějící refresh token, odmítnutí 401/403, síť, porucha úložiště nebo jiná chyba. Bez nového tokenu se zapíše provozní chyba a trvalý marker nedostupného přístupu; s tokenem se marker zhasne. [Přístup a LLU](cgm-pristup-a-llu.md) uvádí rozdíl nečitelného úložiště a chybějícího přihlášení.

<a id="bez-tokenu"></a>
**Bez tokenu serveru** se průchod nevrací hned. Nejprve proběhne krok Syai, příznak živého zdroje a kontrola odpojeného zdroje. Potom [`smiCistCgmBezTokenu`](../reference/mobile/cgm-pristup-a-llu.md#symbol-2e3305a286b164cc) povolí pokračování jen při poruše úložiště nebo při síťovém selhání obnovy s uloženým refresh tokenem a jen beze změny účtu; při neznámé adrese serveru stačí, že se účet nezměnil. Chybějící refresh token (odhlášení), odmítnutá obnova, jiná chyba nebo změna účtu vedou k návratu. Návrat nastane i tehdy, když telefon nemá lokální zdroj. Lokálním zdrojem jsou LLU zrcadla, zapnuté Syai a od R1-C (`488b56866`, 3. 11. 2026, poprvé ve vydaném APK 1.43.0+57, je i ve vydaném APK 1.44.0+58) také přímé čtení Dexcom Share, pokud jsou v trezoru údaje Dexcomu (`maLokalniZdrojCgm`, `dexcomPrimoBezServeru`). Trezor Dexcomu se kvůli bráně čte jen tehdy, když čtení bez tokenu smí a nestačí LLU ani Syai. Bez lokálního zdroje zůstává například uživatel jen s Dexcomem, jehož údaje v telefonu nejsou a data leží jen na serveru. Že přímý Dexcom slouží jako lokální zdroj i bez serveru, je ověřeno automatickými testy; na fyzickém telefonu se zastaveným serverem nevyzkoušeno. Pokračující průchod čte jen přímé LLU, přímý Dexcom Share a Syai a vyhodnotí alarmy. Všechno serverové se přeskočí: pull, záloha, doplnění pro alarm, rizikové skóre, kontrola po jídle, noční vzorec, source-freshness, proactive i push. High-water mark pushe se neposune, takže LLU okno lze po návratu serveru dopushovat. Marker nedostupného přístupu zůstává.

Po získání dat se klíč účtu a serveru znovu porovná s hodnotou ze začátku průchodu (vnořená [`ucetSeZmenil`](../reference/mobile/cgm-synchronizace-celek.md#symbol-495827d2ce5100cb), která před každým porovnáním znovu načte předvolby). Pokud se mezitím změnil, průchod se vrátí bez vyhodnocení alarmu, bez zápisu stavu Syai, bez odsunutí pojistky mrtvého muže a bez pushe, protože načtená data mohou patřit předchozímu účtu. Uživatel o přeskočení nedostane zprávu; důvod jde jen do ladicího výpisu (FIND-D3-932). Alarm vyhodnotí až další průchod pod novým účtem, nejpozději v dalším pravidelném cyklu. Protože se pojistka neodsune, opakovaně přeskočené průchody nakonec ohlásí výpadek hlídání. Zapíše se jen značka doběhnutí lease. Chyběl-li klíč na začátku, kontrola se neuplatní a alarmy se vyhodnotí jako dřív.

Závěrečný `_bgFlushTelemetry` stojí za vnějším catch, nikoli ve vnitřním finally, které po získání lease zapisuje jen značku doběhnutí. Odmítnutá lease, chybějící přístup bez povoleného lokálního čtení, změna účtu a nezdařené získání dat s return jej přeskočí. Naproti tomu výjimka zachycená vnějším catch vede k pokusu zapsat obecnou chybu exception a potom může dojít k flush. Ani vlastní chyba evidence v tomto catch nemá zablokovat tento závěr.

Tyto rozdíly nejsou důkazem, že skutečný reportér nebo server obdržel každý tep. Flush je další helper s vlastními podmínkami a chybovými hranicemi.

<a id="zdroj-dat"></a>
## Primární server, přímé LLU a záloha

Serverová cesta, záloha, doplnění pro alarm a push potřebují backendový přístup; přímé LLU, přímý Dexcom Share a Syai jej při [povoleném čtení bez tokenu](#bez-tokenu) nepotřebují. O přímém LLU rozhoduje nenull uložený LLU token a nenull patientId; tato podmínka sama neodmítá prázdné řetězce. Při chybějící položce průchod od R1-C nejdřív zkusí přímý Dexcom Share (`nactiDexcomPrimo`, jen s údaji Dexcomu v trezoru); jeho body se zpět na server nepushují. Teprve když nic nedodá, jde na vlastní server, pokud je token. Bez dat z Dexcomu i serveru a bez měření Syai se průchod vrátí; s měřeními Syai pokračuje. Po úspěchu přímého Dexcomu lze s tokenem ještě dotáhnout serverová data druhého senzoru do alarmExtra, jen pro výběr alarmu.

Serverová closure nejdřív použije okno posledních 20 minut s limitem 200 a newest_first. Při úspěšné HTTP 200 odpovědi bez přidaných řádků zkusí starší náhradní dotaz limit=3. Neúspěšný HTTP status se neřeší přechodem na menší okno: vrací chybu. Při 401/403 lze jednou získat nový token a zopakovat stejný dotaz. Přesné URI, parsování a chyby mají [samostatnou referenci přenosu](cgm-prenos-a-okna.md).

Přímé LLU jde přes vnořenou fetchFromLlu. Vrácený kód chyby nebo výjimka převedená guardLluFetch vyvolají serverovou zálohu, pokud je token. Když záloha nejde nebo nic nedodá, zkusí se od R1-C přímý Dexcom Share. Teprve když ani ten nic nedodá, průchod se vrátí; jen s měřeními Syai pokračuje s vyprázdněným seznamem readings. Ta nejprve nastaví fromServer a uloží původní LLU kód, vyčistí případně již naplněný seznam readings a teprve potom táhne serverová data. Částečně rozparsovaná LLU série se tak nemá smíchat s náhradní serverovou sérií.

Po úspěchu přímé LLU lze podle pravidla prioritního zdroje dotáhnout druhý senzor do alarmExtra: od R1-C nejdřív přímo z Dexcom Share, při neúspěchu s tokenem ze serveru. Tato řada doplňuje jen výběr alarmu. Do přímého LLU pushe se nepřidává. Chyba tohoto doplnění nezastaví dostupná LLU data a nepřepíše diagnostiku zdravé přímé cesty.

**Omezení FIND-D3-685:** obnovený token serverového pullu se ukládá do místní proměnné serverToken. Pozdější dotazy rizika, kontrol po jídle, nočního vzorce, source-freshness a proactive nadále používají dříve zachycený backendToken. Syntetický případ potvrdil nový Bearer v opakovaném pullu a původní Bearer v následném dotazu rizika. Není tím prokázáno skutečné odmítnutí konkrétní session; kód však těmto pozdějším dotazům v tomto průchodu nepředá právě obnovenou hodnotu.

<a id="llu-graph"></a>
## LLU graf, jednotlivé řádky a jejich identita

**Pravidlo `CALC-CGM-LLU-GRAPH-ORCHESTRATION`** popisuje okolí parseru, ne novou definici jednotek nebo časového pásma.

Pokud account-id chybí či je prázdné, fetchFromLlu zkusí relogin před prvním GET. Pokud tento pokus nic nevrátí, metoda přesto může pokračovat původním tokenem. Login-id zkusí přečíst z bezpečného úložiště; chyba znamená vynechanou hlavičku. Vnořená fetchGraph čte aktuální region z prefs při každém volání, používá výchozí api-eu.libreview.io a původní helper hlaviček. HTTP čekání má 15sekundový timeout.

HTTP 401 spustí jednu obnovu LLU přihlášení a jeden opakovaný graf. Jiný neúspěšný konečný status vrátí kód llu_http_status. Jen HTTP 200 se parsuje. Odpověď musí mít neprázdný graphData a číselnou jednotku connection.glucoseMeasurement.GlucoseUnits; tato podmínka platí i před posouzením jednotek jednotlivých položek.

Pro každou mapovou položku je potřeba String Timestamp. Chybějící čas se přeskočí. Nechybějící hodnota jiného typu může při přetypování vyhodit výjimku; pak rozhoduje guard a záloha celého fetch, nejde o tiché přeskočení tohoto jediného řádku. Hodnota se předá sdílenému parseru s jednotkou položky, pokud není null; jinak s jednotkou grafu. Neplatná či nejednoznačná hodnota se přeskočí. Čas se předává společnému Abbott parseru s jednou načteným pásmem profilu pro celý batch. Neparsovatelný nebo budoucí čas se přeskočí. Tyto dva parsery mají vlastní algoritmy; orchestrace je nenahrazuje.

Výstupní mapa obsahuje value v mmol/l, normalizovaný UTC ISO čas, source=libre_api a deterministický klíč libre_api_epochSeconds. Jde o epochové sekundy, nikoli náhodné UUID. Další původní pole se do této mapy sama nekopírují; [nález k příznaku kalibrace](cgm-alarm-adaptery.md) je proto relevantní i pro celkový tok. Pokud po průchodu nic nezůstane, vrací se no_readings a může následovat serverová záloha.

Označení úspěšného CGM fetch používá nejnovější čas měření ze série. Úspěšný HTTP graf nebo právě provedené stažení nedělají ze starého bodu čerstvý.

<a id="alarmy-a-watchdog"></a>
## Alarmová řada před informačními hláškami a pushem

Před výběrem se u zapnutého Syai zapíše jeho stav, tedy živost a ověření odesílatele; tento helper nehází. Výběr dostává readings, alarmExtra a alarmová měření Syai ze stejného kroku. Pro každý alarmový cíl pracuje s jeho vlastní řadou a zdrojem. Je-li alespoň dvojice bodů, pošle do trendRateForAlarm nejvýše prvních 40 bodů. Potom zavolá checkGlucoseAlarm s hodnotou, trendem, skutečným časem měření a identitou zdroje.

Diagnostický bg_last_alarm_ts se monotónně posouvá podle nejnovějšího předaného cíle. Jeho posun sám nepotvrzuje, že evaluátor skutečně vydal alarm: vnitřní brány mohou oznámení odmítnout. Chyba v alarmovém bloku má vlastní catch.

Až potom se řeší informace o náhradním prioritním senzoru a volá armWatchdogOnDelivery s původním readings doplněnými o čerstvá měření Syai. Kvůli předchozímu catch může být helper watchdogu dosažen i po chybě alarmového bloku. Stále platí dříve evidovaný FINDING-WATCHDOG-FRESH: neprázdný seznam a provozní zapnutí nejsou úplný důkaz čerstvé, bezchybně posouzené alarmové řady. [Pojistka](monitor-watchdog.md) má samostatný výklad a vlastní důkazy.

Navazující upozornění a jejich odlišné podmínky popisuje [další kapitola](cgm-navazujici-upozorneni.md). Nejsou zpětným potvrzením správnosti předchozího alarmového průchodu.

<a id="push-a-zaver"></a>
## Co znamená serverová aktivita a přímý push

Push se přeskočí bez tokenu nebo adresy serveru a také tehdy, když se před pushem změnil účet. Při fromServer se získané body neposílají zpět. Data z přímého Dexcom Share (od R1-C) se nepushují, nezapisuje se pro ně push-success a staré LLU zrcadlo se kvůli nim nemaže. Pokud server nic nedodal a průchod jel jen ze Syai, aktivita se nezapíše. Jinak se zapíše provozní push-success, který v této větvi znamená aktivitu cyklu, nikoli nový síťový POST. Jestli šlo o LLU zálohu a první serverový zdroj je pozitivně rozpoznán jako jiný zdroj než Libre (Dexcom nebo jiný registrovaný zdroj, například Syai), zkusí se vyčistit staré LLU zrcadlo a smí se vyčistit chyba. U jiného zdroje může původní LLU chyba zůstat viditelná, i když záloha dodala data. Bezpečné přihlašovací údaje toto čištění zrcadla samo neodstraňuje.

Přímá LLU větev vybere body podle high-water mark a překryvu. Alarmová fáze již pracovala nad plným seznamem; filtr určený pro push ji zpětně nemění. Při prázdném výběru se POST přeskočí a zapíše se provozní úspěch. Jinak se pošle batch, při 401/403 lze jednou obnovit backendový token a stejný batch jednou zopakovat.

Pouze 200/201 se v tomto calleru považují za úspěch. Nejprve se zapíše provozní úspěch a pak značka podle odeslaných řádků. Tělo odpovědi se parsuje až následně a chyba jeho JSON nemá přepsat již evidovaný úspěch. FIND-D3-675 zůstává platný: jednotlivé rejected_items zde nejsou potvrzením, které by řídilo posun značky. Celkový syntetický průchod s accepted_count=0 a odmítnutou položkou stále posunul high-water mark podle odeslaného bodu. Nejde o důkaz nevratné ztráty skutečných měření nebo konkrétního zmeškaného alarmu.

Měření Syai za push kurzorem posílá samostatně `_bgPushSyai`, jen s tokenem, známou adresou a nezměněným účtem. Jeho chyba nemá měnit stav Libre pushe; kurzor a podporu serveru popisuje [Syai v telefonu](syai-prijem-a-fronta.md).

## Rozsah důkazů

<a id="zmeny-tela"></a>
Proti revizi souboru z 19. října (`acea272d`, U15), na které proběhlo vykonání níže, změnilo tělo do vydaného APK 1.41.0+55 pět commitů: `e3a717d7` (adresa serveru, brána bez tokenu, kontrola změny účtu, serverové kroky jen s tokenem), `5240b2ef` (krok, alarmová měření a push Syai), `c58c7884` (převzetí lease podnětem Syai a značka doběhnutí), `0a20899a` (příznak živého zdroje z pozadí) a `47fd70c0` (pozdější kontrola odpojeného zdroje). Prahy, kanály ani texty alarmů tyto změny v metodě neupravují. Mimo tuto metodu se ve stejném období změnil zápis čísel v textu predikce hypoglykémie (desetinná čárka) a pravidlo zobrazení a zrušení upozornění na odpojený zdroj (id 41); vyhodnocení a prahy glukózových alarmů zůstaly beze změny. Nové části jsou ověřené čtením zdroje, nikoli vykonáním.

Pomocné definice přidané těmito commity mají od 31. října vlastní karty: rezervace a podnět Syai a kontrola změny účtu v [referenci celé synchronizace](../reference/mobile/cgm-synchronizace-celek.md#symbol-263811d119463d23), typ obnovy, klasifikace a brána bez tokenu v [referenci přístupu](../reference/mobile/cgm-pristup-a-llu.md#symbol-fd32e4f233b1e05c), rozpoznání jiného zdroje než Libre a stav Syai v [provozním stavu](../reference/mobile/cgm-provozni-stav.md#symbol-1eb99c337c3ab118), push Syai a podpora serveru v [přenosu](../reference/mobile/cgm-prenos-a-okna.md#symbol-7972d3670d5558e3) a stav Syai pro text oznámení 41 v [pruhu a oznámení](../reference/mobile/cgm-pruh-a-oznameni.md#symbol-814fc579b3142f47). Všech dvanáct je ve vydaném APK 1.41.0+55, ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v repozitáři shodných; jsou přečtené ze zdroje, ne vykonané.

81 případů vykonalo celé původní tělo revize `acea272d` včetně jeho vnořených funkcí a callbacků. Dvanáct dříve přezkoumaných helperů bylo vloženo jako původní podpůrný kód; jejich staré samostatné případy se znovu nezapočítávají. Další dva případy samostatně ověřily překrytí po vypršení lease s řízenými logickými hodinami. Původní 15sekundový timeout grafu se nezkracoval a v samostatném scénáři skutečně vypršel.

Síť, bezpečné úložiště, předvolby, notifikace a navazující výpočty měly výslovné RAM poskytovatele. Řízený DateTime měnil jen now; konstruktory, parsování a časovou aritmetiku předával Dart core. Umělé ISO časy v testovacím LLU provideru nejsou potvrzením skutečného Abbott formátu nebo DST algoritmu. Neproběhl import celé aplikace, CGM služby, účet, telefon ani klinická zkouška. První příprava nosiče doplnila chybějící rozhraní výjimky klienta a dvě původní mapovací metody před prvním úplným úspěšným během; aplikace se neměnila.

Vlastník: mobilní orchestrace CGM. Přezkum 23.10.2026, statická revize vydaného těla 31.10.2026 bez nového vykonání; [evidence](../vyvoj/overeni-dokumentace.md#overeni-cgm-synchronizace-celek-20261023), [reference](../reference/mobile/cgm-synchronizace-celek.md) a [platnost vydání](../zmeny/vydani.md). Pokrytí definic tohoto souboru není pokrytí celého mobilu ani důkaz klinické vhodnosti.


<a id="cgm-plan-cesty-20261105"></a>

## Plánovací helper a druhý senzor: přesný rozsah z 5. 11. 2026



`planCestyCgm` sestaví návratový seznam z příznaků LLU, přímého Dexcomu a serveru. V cíleném literálním hledání v aplikačním `mobile/lib` je nalezena pouze jeho deklarace; další match je testový soubor, jehož tělo nebylo čteno nebo spuštěno. Stav je **DECLARED_NO_RUNTIME_CALLER_FOUND_IN_SCOPED_LIB_SEARCH**. Následující tabulka popisuje přesně návrat helperu, nikoli doložené pořadí skutečných síťových kroků. Není to ani důkaz globální absence jeho volání.



Technická karta `CALC-CGM-BACKGROUND-SOURCE-PLAN` má tři povinné vstupy typu `bool`, které nepřijímají `null`, a výstup `List<KrokCestyCgm>`. Příznak serveru neprověřuje token, adresu nebo dostupnost; příznaky LLU a Dexcomu samy nedokládají připojený senzor nebo aktuální fyziologické měření. Enum má hodnoty `llu`, `server`, `dexcomPrimo`; pořadí jeho deklarace nenahrazuje níže uvedené pořadí výsledku.



| maLlu | maDexcomPrimo | maServer | Návratový seznam | Ruční případ |
|---|---|---|---|---|
| false | false | false | `[]` | `D77-BG-PLAN-NR-01` |
| false | false | true | `[server]` | `D77-BG-PLAN-NR-02` |
| false | true | false | `[dexcomPrimo]` | `D77-BG-PLAN-NR-03` |
| false | true | true | `[dexcomPrimo, server]` | `D77-BG-PLAN-NR-04` |
| true | false | false | `[llu]` | `D77-BG-PLAN-NR-05` |
| true | false | true | `[llu, server]` | `D77-BG-PLAN-NR-06` |
| true | true | false | `[llu, dexcomPrimo]` | `D77-BG-PLAN-NR-07` |
| true | true | true | `[llu, server, dexcomPrimo]` | `D77-BG-PLAN-NR-08` |


Všech osm řádků jsou **NOT_EXECUTED** ruční očekávání ze zdroje. Helper nic nečte ze sítě, úložiště nebo účtu; jeho přínosem je přesný oddělený seznam. Existující pravidla serverového alarmového pullu, LLU graphu a úplné dosažitelnosti fází tím nejsou obnovena. [Individuální karta](../reference/mobile/cgm-synchronizace-celek.md#symbol-56d4cc0d0e5ee4ba) uvádí celý podpis a účinky.



### Co znamená druhySenzor



Malá vnořená `nactiDexcomPrimo` nově má pojmenovaný `bool druhySenzor = false`. Dva doložené primární volající používají výchozí hodnotu; doplňkové `alarmExtra` výslovně předává `true`. Při neúspěchu helper `zapsatSelhaniDexcomuDoDiagnostiky` vrátí negaci příznaku: jen kladný výsledek dovolí nastavit lokální `dexcomPrimoKod` a čekat na `_bgRecordFailure`. Tato větev předává `countAsFailure` z výsledku klienta, neslibuje vždy zvýšení čítače. Za prostou negaci nevzniká další výpočetní karta.



Důležitá hranice: před tímto rozhodnutím se již pokusil proběhnout `zapisStavDexcomuPrimo` a zůstává i diagnostický debug. Výjimka stavového helperu se v odděleném try potlačí. Příznak proto neznamená vypnutí všech zápisů, diagnostiky nebo celého senzoru. Při chybějících údajích malá funkce vrátí false ještě před voláním klienta; při úspěchu připojí dodaná čtení do `out` přes `addAll`, bez vlastního řazení, deduplikace nebo ověření čerstvosti.



`D77-BG-CONTEXT-NR-07` — **NOT_EXECUTED**: doplňkové volání s `true` při false výsledku vyčistí `alarmExtra`; jen při `backendToken != null` zkusí `fetchServerInto`. To je vymezený caller kontext, nikoli nový posudek všech alarmů, serverového přístupu nebo doručení. Chyby získání údajů, `_bgRecordFailure` nebo `addAll` zde nemají univerzální lokální catch. [Celý malý helper](../reference/mobile/cgm-synchronizace-celek.md#symbol-46ddca4a838bdb49) rozlišuje všechny pokryté bloky.



Přihlašování, retry, síť a parsování přímého Dexcom klienta mají oddělenou [referenci klienta](../reference/mobile/dexcom-prime-pozadi.md). Tento doplněk je neopakuje a nedokládá skutečný průchod na telefonu. Změna účtu v předávaném callbacku je neměněný omezený kontext; starší posudky celé služby a jejich source piny zůstávají historické.

