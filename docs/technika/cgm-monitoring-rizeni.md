# Rozhodnutí, spuštění a zastavení monitorování CGM

[Technická příručka](README.md) · [Jak číst stav](stav-monitorovani-na-pozadi.md) · [Uživatelský postup](../uzivatel/upozorneni.md) · [Reference dvaceti metod](../reference/mobile/cgm-monitoring-rizeni.md) · [Úklid při změně účtu](uklid-uctu.md)

Tato část BackgroundCgmService spravuje uložené zapnutí, žádosti o start/stop a návazné pojistky. Nezískává tím automaticky měření a neprokazuje doručení alarmu. Úplné initialize, _onStart, synchronizace, telemetrie a diagnostická třída mají vlastní odpovědnosti a jejich převzetí nelze odvodit z těchto dvaceti metod.

## Tři různé odpovědi na otázku zapnutí

| Uložený bgcgm_enabled | isEnabledIn: výchozí přání | isMonitoringOn: runtime brána | reportedMonitoringState: hodnota pro tep |
|---|---|---|---|
| Chybí | true | false | null — rozhodnutí neznáme |
| false | false | false | false |
| true | true | true | true |

HasEnabledDecision pouze zjišťuje přítomnost klíče. Rozhodnutí může zapsat člověk i aplikace při prvním zapnutí. Žádný sloupec tabulky nečte nativní stav procesu. Panel Nastavení používá isEnabled, které nejprve reloadne prefs a pak čte runtime bránu; při chybě vrátífalse. IsRunning je samostatný pluginový dotaz bez vlastního catch.

ReportedCgmSourceConnected používá jiné zrcadlo: existující int cgmNoLiveSourceAt vracífalse, absence null. Nikdytrue, bez ověření stáří značky. Tato pomocná odpověď proto nemůže sama potvrdit zdravý zdroj. Vlastní odeslání a serverové vyhodnocení patří vrstvě tepu, nikoli těmto getterům.

## První zapnutí a session

EnableByDefaultIfUndecided reloadne předvolby. Existující rozhodnutí respektuje a ani nevyžádá tokenový helper. Jinak bere nenull výsledek _loadBackendAccessToken jako hasSession; shouldEnableByDefault dovolí zapnutí jen bez rozhodnutí a s hasSession. Pak čeká na startService a vracítrue. Zachycenou chybu mění nafalse, ale nevrací již provedené zápisy.

Initialize tuto cestu vyvolá při startu aplikace. AuthRepositoryImpl ji volá po uložení přihlášení a po pokusu reenableIfWasEnabled. Není to třetí nezávislé zapnutí z opakovaného průvodce. V tomto ověření byl tokenový helper výslovným RAM poskytovatelem značky; skutečné secure storage, ověření a obnova session se tím znovu netestovaly.

Souběžné dvě nerozhodnuté žádosti nemají atomický zámek. Při řízeném zpoždění poskytovatele obě požádaly o nativní start; neznamená to důkaz dvou skutečných Android služeb nebo dvou oznámení.

## Co dělá start

1. Zapíše bgcgm_enabled=true.
2. Pokusí se v jednom try odstranit značku posledního potvrzeného push a posledního plného push. Chyba první operace může přeskočit druhou; výjimka nezastaví start.
3. Čeká na FlutterBackgroundService.startService. Jeho bool návrat nevyhodnocuje a neprovádí následné isRunning.
4. Zavolá BackgroundMonitorWatchdog.heartbeat.
5. Pokusí se registrovat WorkManager úlohu; chybu registrace zachytí.

WorkManager dostává unikátní jméno glucobite-cgm-fallback, název cgmFallbackSync, frekvenci 15min, politiku keep a síťovou podmínku connected. To je požadavek na plánovač, ne vlastní měření přesného intervalu spuštění. Tělo úlohy a provozní tep jsou samostatné části.

Nativní start může vrátitfalse bez výjimky; toto tělo potom pokračuje pojistkami. Při výjimce může naopak zůstat uložené zapnutí, přestože další kroky neproběhly. Proto true automatického zapnutí ani úspěšné dokončení metody neprokazují Dartcyklus nebo čerstvá data. Pojistka watchdog má vlastní best-effort catch a sleduje úspěch plánování odděleně; její návrat není potvrzení budoucího doručení.

## Stop, odhlášení a obnova

StopService nejprve uložífalse, potom odešle invoke(stopService). Nečeká na potvrzení skutečného ukončení. Při vypnulUzivatel=true zavolá odzbrojení watchdogu; výchozífalse pojistku ponechá. Pokus o zrušení unikátní WorkManager úlohy má vlastní catch. Selhání preference nebo invoke může přeskočit pozdější kroky a nevytváří rollback.

Nastavení předává při vědomém vypnutítrue. Podpůrné odhlašovací cesty musí předat odpovídající důvod; výchozífalse nepřičítá zastavení vůli člověka. Konkrétní heartbeat/disarm watchdogu své chyby zachytávají. Testy s uměle vyhazujícím poskytovatelem watchdogu jsou pouze zkouškou struktury volajícího, nejsou dokladem dosažitelné výjimky skutečné implementace.

RememberEnabledAndStop uloží vlajku budoucí obnovy podle isEnabledIn. Nerozhodnutého si proto pamatuje jako true. Potom teprve zastavuje; při pozdější chybě vlajka může přetrvat. ReenableIfWasEnabled ji při true nejprve smaže a až potom startuje, takže při chybě startu už může být spotřebovaná. Sama session neověřuje; spoléhá na autentizační pořadí volajícího.

Tyto klíče nejsou samy názvem účtu oddělené. AccountSwitchCleanup maže rozhodnutí/obnovovací vlajku i kanonické a legacy prahy při změně člověka; konkrétní úklid má [samostatný výklad](uklid-uctu.md). Přenést předchozí přání do nového účtu není obecné chování povolené existencí obnovovací metody.

## Prahy a pravidlo ztráty signálu

GetHighThreshold čte kanonickou hodnotu, potom legacy a default 10,0mmol/l. GetLowThreshold obdobně default 3,9mmol/l. IsSignalLossEnabled má kanonický/legacy/defaulttrue. Známé 0nebofalse nejsou chybějící data a přebijí fallback. Tyto gettery samy nereloadují cache a nechytají chyby.

Settery zapisují jen kanonické klíče. Neodstraňují legacy hodnotu, nevalidují finiteness či vzájemné pořadí prahů a nevyvolávají okamžitý alarm. Jejich interní kontrakt nelze zaměnit za případná omezení obrazovky. Samotné zapnutí ztráty signálu neříká, zda měření skutečně přichází. [Prahová a trendová pravidla](../medicina/alarmy.md) mají další podmínky.

## Rozsah ověření

20přesných původních metod a16konstant vykonal samostatný Dart VM s RAM předvolbami/cache a zaznamenávajícími poskytovateli pluginu, WorkManageru, watchdogu a session značky.52/52nových případů prošlo v prvním úplném běhu. Ověřené jsou volby, pořadí, zachované a spotřebované značky, nativní návratfalse, řízené chyby, souběh a kanonické/legacy hodnoty. Skutečné pluginy, preference zařízení, tokeny, plánovač, síť, telefon nebo doručení nebyly použité. [Přesné důkazy](../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

[Provozní snímek a časové značky](cgm-provozni-stav.md) nyní samostatně popisují diagnostickou třídu, chyby a omezený účel záměrů nositelností.

[Přesný význam nenull tokenu v background loaderu](cgm-pristup-a-llu.md) rozlišuje návrat helperu od ověřené session a doplňuje migraci legacy předvoleb.

[Samostatné dorovnání připomínek](cgm-pripominky-a-kontroly.md) vysvětluje, proč jejich obsluha při otevření aplikace nezávisí pouze na úplném syncu.

[Podrobný životní cyklus](cgm-zivotni-cyklus.md) rozlišuje úspěšný guard, chybu guardu, nativní požadavek start a skutečné vykonání ticků.
