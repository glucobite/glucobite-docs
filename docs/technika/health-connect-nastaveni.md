# Nastavení Health Connectu v telefonu

[Uživatelský postup](../uzivatel/health-connect.md) · [Reference všech 19 definic](../reference/mobile/health-connect-nastaveni.md) · [Zdroje nositelností](wearable-zdroje.md) · [Pravidlo oprávnění](../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions)

`garmin_setup_page.dart` je aktivní stránka Nastavení zdraví, dosažitelná z Menu → Zdraví & wearables → Health Connect přes `/garmin-setup`. Historický název souboru neznamená Garmin SSO. Veřejný widget dovoluje injekci služby a URL openeru; produkční route předává null a služba pochází z GetIt registrace v injection.dart. Žádné přihlašovací pole zde není. Podmíněné Připojit u serverového řádku health_connect může vést na tutéž route, pouze když connected==false.

## Jednotlivé stavy a pořadí větví

State začíná loading=true, available=false, unknown oprávněním a prázdným seznamem zdrojů. `initState` spustí `_checkStatus` bez čekání. Ten nejprve nastaví loading a vymaže chybu, zjistí dostupnost, při dostupnosti ověří oprávnění a nakonec vždy čte cache. Nová měření se v této metodě nečtou. Po zachycené výjimce i úspěšném dokončení publikuje lokální hodnoty a vypne loading, pokud je stále mounted. Neukončená závislost nemá stránkový timeout. Také selhání cache po úspěšných oprávněních vyvolá obecnou chybu celé kontroly.

`_unknown` je error!=null nebo available&&status.isUnknown. Nedostupnost bez výjimky proto sama neznamená neověřený stav. `_connected` je error==null&&status.isGranted; nekontroluje _available ani data. Build nejprve pro loading zobrazí pouze indikátor. Ve zbytku ukáže stav a případné zdroje a šest oprávnění.

| Akční větev v pořadí | Dostupné akce |
|---|---|
| statusError!=null | Zkusit znovu z oddílu neověřeného stavu; bez instalace a settings. |
| !available | Nainstalovat Health Connect. |
| unknown při available | Zkusit znovu a Otevřít Health Connect nastavení. |
| connected | Aktualizovat oprávnění a Otevřít Health Connect nastavení. |
| isPartial | Výčet chybějících, Otevřít Health Connect nastavení a Zkusit systémový dialog. |
| jinak | Povolit přístup a Otevřít Health Connect nastavení. |

Oprávnění používají skupiny služby v pořadí Kroky, Spánek, Tepová frekvence, Klidový tep, Saturace kyslíkem a Spálené kalorie. Unknown přepíše všechny ikony otazníkem; ostatní stavy zobrazují membership granted. Názvy i ostatní texty této stránky jsou pevně české. Výpis zdrojů není výběr priority a může pocházet z cache, která má vlastní třicetiminutový filtr podle celých minut. Nejde o důkaz čerstvého měření.

## Žádost a zpětná vazba

`_requestPermissions` čeká na službu, která před i po požadavku znovu čte stav. Čte šest skupin, nativní žádost přidává sedmé ExerciseSession. Nedostupnost cvičení se nepočítá jako chybění jedné ze šesti čtených skupin. Android 14+ větev vlastního kanálu a starší coarse plugin větev mají rozdílnou podrobnost; nelze automaticky slibovat individuální zjištění každé skupiny na každé platformě.

Stránka převezme výsledný status a vymaže chybu; dostupnost nezjišťuje znovu. Při canAttemptRead se pokusí načíst dnešek a jen nenulovým výsledkem změní seznam zdrojů. Služba může místo nového čtení vrátit cache. Chyba fetch se pouze loguje a neovlivní hlášku o oprávnění. Samotná stránka nevolá denní upload ani HR upload. Zelená zpráva je tedy o oprávnění, nikoli o nových datech nebo server ACK.

Čistý `requestFeedbackMessage` má prioritu granted → unknown → systemWontAskAgain → dialogUnavailable → běžně chybí. systemWontAskAgain je modelová podmínka !changed&&!dialogUnavailable&&!granted&&!unknown. changed srovnává počet skupin granted, nikoli jejich úplnou setovou identitu. Text Android už dialog nezobrazí proto není nově prokázané čtení USER_FIXED nebo počtu odmítnutí. Žádná univerzální platformová nebo klinická garance se z komentáře nepřebírá.

Nativní pending brána může odmítnout druhou žádost jako HC_BUSY; tato stránka sama nemá busy/debounce ani vypnutí tlačítek během request. Více kontrol nemá generaci nebo CAS: poslední dokončené setState může přepsat novější snímek. mounted chrání jednotlivé pozdní UI aktualizace, nezruší již rozběhnutou práci.

## Externí aplikace a skutečný návrat

Instalační tlačítko používá pevný Play odkaz s package com.google.android.apps.healthdata. `_launch` deleguje na injekci nebo url_launcher v externalApplication. False/výjimka vede na konkrétní českou chybu; true pouze ukončí handler. Instalace, nová dostupnost ani návrat uživatele se zde nekontrolují.

Settings akce nepoužívá tento URL opener. Awaituje `HealthConnectService.openSettings` a potom `_checkStatus`. Služba zkouší intent HEALTH_HOME_SETTINGS, jinak Play stránku; výjimky loguje, nepředává stav otevření a ani návrat false z launch nepřekládá na chybu uživateli. Dokončení tohoto Future není doklad skutečného návratu z externí obrazovky. Setup stránka nemá lifecycle resumed observer. Kontrola po skutečné změně může vyžadovat Zkusit znovu nebo opětovné otevření stránky.

Mezi await settings a zahájením `_checkStatus` není mounted guard. Kontrola sama má guard až před závěrečným setState; její úvodní setState je dříve. U opuštěné stránky proto nejde z tohoto kódu slíbit úplné potlačení pozdního UI volání. To je zdrojová hranice, nikoli zde pozorovaný incident.

## Samostatná synchronizace a normativní podklad

`HealthConnectForegroundSync` se registruje s fetchDayData, syncDailyToServer a syncHRTimelineToServer. Dashboard spouští onForeground při inicializaci a resumed a zastavuje časovač při paused/dispose. Výchozí brzdy jsou 20 minut pro dnešek, tik 10 minut, backfill 6 hodin / 7 dnů a společný strop tří neúplných pokusů pro prázdné nebo částečně selhané dny. Souhrn a HR série mají odlišný úspěch. Tyto vlastní hodnoty nejsou frekvence fyziologických měření ani univerzální retence Health Connectu. Funkce této vrstvy jsou popsány samostatně; zde se jejich významy ani parsery neduplikují.

Technický kontrakt [PermissionController](https://developer.android.com/reference/androidx/health/connect/client/PermissionController) vrací množiny oprávnění a vyžaduje jejich interpretaci. [Oficiální příprava a udělování přístupu](https://developer.android.com/health-and-fitness/health-connect/get-started) rozlišuje systémový modul Android 14+ a samostatnou aplikaci na nižších verzích a připomíná možnost pozdějšího odvolání přístupu. Tyto autority nedokazují správnost místní aplikace, systémového telefonu ani její heuristiky systemWontAskAgain.

Pravidlo CALC-ANDROID-HC-PERMISSIONS propojuje nativní výsledek s deseti relevantními definicemi této obrazovky a s uvedenými mezemi zpětné vazby. Ověření tohoto bloku je zdrojové: celý vlastní soubor, 19 přesných AST definic, čtyři role callbacků, relevantní callery a závislosti. Nové nativní, preference, HTTP, SQL nebo vykonané aplikační případy: 0. [Platnost](../zmeny/vydani.md).
