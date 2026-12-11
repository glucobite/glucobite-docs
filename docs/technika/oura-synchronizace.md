# Oura: pravidelný sběr a pokus při otevření aplikace

[Migrace 0093 a záložní skóre](migrace-korekce-idempotence-a-kotvy.md) pouze přidává místo; zálohu teprve podle svých podmínek vyplňuje opravný skript nebo současný sync.

[Uživatelský návod](../uzivatel/oura.md) · [Plánované úlohy](sber-planovane-ulohy.md) · [Serverová reference](../reference/backend/oura-sber.md) · [Mobilní reference](../reference/mobile/oura-popredi.md) · [API](../api/oura-synchronizace.md)

Údaje nejprve přecházejí z prstenu do cloudu Oura. GlucoBite je následně stahuje na svůj server a mobil načítá jeho výsledky. Úspěch jednoho kroku neprokazuje dokončení ostatních. Čas pokusu, čas databázového zápisu a čas měření proto mají odlišný význam.

Tato kapitola popisuje současné tělo sběru a popředí ve snímku z 22. října. Projektová [evidence vydání](../zmeny/vydani.md) již dokládá backend 1.43.0 a běžné APK 1.34.0+48; dřívější poznámka o nedoloženém nasazení 1.41.0 už neplatí. Nové živé měření provozu zde neproběhlo. Vlastník: integrace Oura a mobilní Přehled. [Celé připojení, router a převody klienta](oura-pripojeni-a-klient.md) mají samostatný úplný výklad.

## Jedna serverová smyčka, dva rozsahy

| Větev | Výběr účtů | Práce |
|---|---|---|
| První a každý další dvanáctý pokus | Všechny aktivní uživatelské účty | Pozorování souhlasu, Oura s days_back=7, Garmin agregace a Garmin pozorovatel |
| Ostatní pokusy | Aktivní účet s aktivním tokenem Oury, který není vyhodnocený jako vyžadující opětovné připojení | Pouze Oura s days_back=2 |

Po dokončení každého pokusu smyčka čeká **1800 sekund**. Interval mezi začátky zahrnuje dobu práce. První plný průchod nečeká na úvodní časovač; další plné sloty odpovídají pořadím 12, 24 a dále, počítáno od nuly. Přibližných šest hodin tedy není pevný kalendářní termín.

Pořadí se zvýší ještě před získáním společného zámku. **Obsazený zámek nebo chyba plného pokusu jeho slot spotřebuje.** Následující pokus je rychlý; plný rozsah přijde znovu až na další násobek dvanácti. Restart vrátí čítač na nulu. Další instance má vlastní čítač a fázi; PostgreSQL zámek brání překryvu chráněné práce, nikoliv automaticky stejnému rozvrhu instancí.

Rychlá větev deduplikuje a seřadí ID účtů. Token s expirací přesně šest hodin před nynějškem ještě projde; striktně starší neprojde. Chybějící expirace sama neznamená vyřazení. To není potvrzení platnosti připojení: vlastní tokenová služba má další podmínky.

Kontrola souhlasu a Garmin se provádějí jen v plné větvi. Oura pozorovatel přísunu běží po každém skutečně zahájeném uživatelském pokusu obou větví. Jeho prahy 48 hodin a omezení opakovaných chyb na 12 hodin se nezměnily. Rychlejší sběr není nový telefonní alarmový mechanismus.

## Datové okno a omezení četnosti

Služba počítá konec podle dne v časovém pásmu účtu a začátek jako **konec minus days_back**. Pro lokální 18. říjen a days_back=2 jsou odeslané datumové hranice 16. a 18. října. Parametr tedy nelze vysvětlovat prostě jako „včerejšek a dnešek“. Přesné zahrnutí hraničních dat poskytovatelem tato lokální kontrola neověřovala. Tepové časové hranice vytváří samostatný převod lokálních půlnocí do UTC.

Obě serverové větve předávají cooldown_sec=1200. Automatický pokus před uplynutím dvaceti minut od posledního dokončení skončí skipped. Přesná rovnost dovolí běh. Ostatní volající bez tohoto parametru mají stále výchozí hodinu; force=True kontrolu obchází. Ruční tlačítko používá days_back=3 a force=True.

Paměť posledního dokončení je lokální pro proces a účet. Restart ji ztratí; není to databázový čas posledního měření ani koordinace více workerů. Zpětný posun hodin může pokus potlačit déle. Pravidelný zámek zároveň neobaluje samostatný HTTP požadavek z mobilu.

## Co znamenají completed, partial a fresh

Hlavní služba postupně volá spánek, denní skóre spánku, připravenost, tep a SpO₂. Návratové chyby kategorií shromáždí, dostupné změny commitne a vrátí partial. Bez takových chyb vrací completed. Oba stavy mohou mít všechny počty nulové. Čas posledního dokončení se nastaví **po commitu**, ještě před čtením nejnovějšího času měření.

Proto **fresh znamená „nedávno doběhl pokus“**, nikoliv „prsten nedávno něco změřil“. Také partial s chybami všech kategorií a nulovými počty může následující požadavek na dvacet minut zklidnit. Výjimka před dokončením čas nenastaví. Chyba čtení nejnovějšího měření až po commitu ponechá dokončení, ale vrátí latest_measurement_at=null.

[Podmíněný endpoint](../api/oura-synchronizace.md) nejprve ověří existenci tokenového řádku. Při žádném vrátí not_connected. Při existujícím řádku a nedávném dokončení vrátí fresh; tento předběžný dotaz sám nekontroluje aktivitu ani expiraci tokenu. Jinak vyvolá nucený krátký pokus. Dva souběžné požadavky mohou oba projít kontrolou stáří; není zde společný zámek na celý sync účtu.

## Co dělá mobil při otevření

Dashboard volá sdílený OuraForegroundSync při vytvoření stavu a při návratu lifecycle do resumed. Na dokončení nečeká. V přečtených volajících se tato cesta nespouští z CGM služby ani WorkManageru. Koordinátor sám lifecycle neověřuje; závisí na těchto místech volání.

Pro stejný účet dovolí nejvýše jeden pokus za **deset minut od začátku požadavku** a jeden běžící požadavek současně. Chyba, 404 staršího serveru i fresh spotřebují časovou brzdu. Chybějící registrovaný klient ji nespotřebuje. Přesná desetiminutová hranice a zpětný skok hodin umožní další pokus.

Změna generace účtu ruší časovou brzdu, ale neobchází právě běžící požadavek. Pokud se účet změní během čekání, starý výsledek nevyvolá obnovu odznaků. Nový pokus se sám nezařadí do fronty; musí přijít další volání po skončení starého. Návratová hodnota starého požadavku zůstává výsledkem původního účtu, současný Dashboard ji však nepoužívá.

## Obnova tří zobrazení

Completed nebo partial způsobí invalidaci cache oura:latest, oura:sick-day-check a oura:morning-strain a zvýšení notifieru. Rozhodnutí mobilního getteru stahlNovaData vychází pouze ze statusu; jeho název neznamená, že se prokázala nová měření.

Odznak připravenosti Oury, panel nemoci a odznak ranní zátěže v initState přidávají posluchače a v dispose jej odebírají. Notifier vyvolá jejich vlastní načtení. Fresh, not_connected, skipped ani error tento signál neposílají. Stejně tak samotná invalidace cache není důkaz nového vykreslení; chyba navazujícího načtení má vlastní chování. Například odznak připravenosti mění uloženou hodnotu až při available=true.

## Ověření a jeho hranice

**107 serverových a 58 mobilních kontrol** vykonalo původní vybraná těla. Server použil pevné hodiny, SQL v paměti a výslovné náhrady poskytovatele, session, zámků a čekání. Mobil použil původní Dart s řízeným Dio, účtem, hodinami, cache a notifierem. Ověřeny časové hrany, typy výsledků, spotřeba slotu, výběr účtů, chyby a souběh.

Celý backend, autentizační dependency, skutečný token, cloud Oura, PostgreSQL zamykání ani Flutter obrazovka neběžely. Dashboardové volání a registrace posluchačů byly ověřeny čtením. Výsledky nedokládají úspěšnou synchronizaci fyzického prstenu ani klinickou vhodnost navazujících skóre. [Podrobná evidence kontrol](../vyvoj/overeni-dokumentace.md#overeni-u12-oura).

[Přesné helpery provideru a autentizace](oura-provider-auth.md) doplňují 26 individuálních výkladů: daily/HR stránkování, nullable data, výběr spánku, tokeny a jednorázový state. Stav completed a počty samy nedokládají úplný backfill ani dostupnou SpO₂.
