# Místní historie tlaku, HbA1c a váhy

[Technika](README.md) · [Profil a serverová historie](profil-a-mereni.md) · [Synchronizace](synchronizace.md) · [Úplná reference](../reference/mobile/mereni-dao-a-tabulky.md) · [Návod](../uzivatel/profil-a-mereni.md)

Stav odpovídá pracovnímu stromu z 9. října 2026. Všech šest zdrojových souborů DAO a tabulek je přečtených a všech 142 symbolů má významovou kartu. [188 kontrol](../vyvoj/overeni-dokumentace.md#overeni-mereni-dao) vykonalo původní metody na skutečné Drift/SQLite databázi v paměti. Záznamy byly smyšlené; aplikace ani její databáze se neotevíraly.

## Co je místní záznam

Telefon má pro každý typ samostatnou tabulku: blood_pressure_readings, hba1c_readings a weight_readings. Stejně pojmenovaná serverová tabulka je jiné úložiště a může mít jiná omezení. localId je automatické místní číslo; serverId je zpočátku nepovinné číslo backendu. idempotencyKey je textový klíč pro rozpoznání opakovaného přenosu stejného založení. Nový klíč při novém vložení znamená jiný záznam.

Tlak má čas timestamp, povinná celá čísla systolic/diastolic a volitelné pulse, arm, position, note. HbA1c/váha mají measuredAt, reálné číslo value a volitelnou poznámku. Jednotky jsou mmHg a tepů/min, % HbA1c a kg. userId, createdAtLocal a updatedAtLocal jsou povinné. Časy založení a úpravy nemají automatický default; dodává je volající.

Samotné deklarace neobsahují UNIQUE pro serverId ani idempotencyKey, omezení medicínských rozsahů nebo enum stavu. Kontrola skutečného schématu z těchto deklarací dovolila duplicitní klíče i neplatnou zápornou měřenou hodnotu. Nejde o povolený postup v uživatelském formuláři: ten má vlastní validátory a server další vstupní schéma. V této kapitole se přesně odlišuje, kterou vrstvu která kontrola chrání.

## Stav a viditelnost

| Stav | Význam pro místní DAO | Historie / poslední bod | Dávka getPending |
|---|---|---|---|
| pending | Obvykle nové místní vložení; také výchozí SQL hodnota | Zobrazuje se | Ano |
| pending_update | Čekající oprava serverového bodu | Zobrazuje se | Ano |
| deleted | Čekající požadavek na smazání; řádek ještě existuje | Skryje se | Ano |
| synced | Obsah potvrzený jako odeslaný nebo převzatý | Zobrazuje se | Ne |
| Jiný text | Schéma jej samo nezakazuje | Zobrazuje se, pokud nejde o deleted | Ne |

getByTimeRange používá oba krajní časy včetně, sestupné pořadí času a výchozí limit 500. Stejný čas nemá další třídění podle ID. getLatest vybírá první takto nejnovější bod bez deleted, včetně dosud neodeslaného. Proto profil může ukazovat místní hodnotu dříve než server. Trendová obrazovka výsledky dodatečně převrací do vzestupného časového pořadí.

getPending vrací nejvýše 100 řádků bez ORDER BY. Samotný dotaz není záruka chronologického odbavení ani úplného vyprázdnění fronty. Zahrne také deleted bez známého serverId; co s takovým bodem udělá odesílání, určuje další vrstva.

## Uložení a oprava

insertReading provede prosté vložení a vrátí localId. Nedělá upsert ani hledání stejného klíče. updateByLocalId zapíše jen přítomná pole companionu a vrátí počet upravených řádků. Neexistující ID vrátí 0. Metoda sama nemění stav synchronizace ani čas updatedAtLocal; při uživatelské opravě je musí odpovídajícím způsobem dodat volající.

Výslovné Value(null) lokálně vymaže nepovinnou poznámku. Nepřítomné pole ji nechá beze změny. To je odlišné od současného serverového PATCH měření, který null poznámku/puls přeskakuje; souvislost popisuje [profil a měření](profil-a-mereni.md).

## Jak se potvrzuje odpověď serveru

Představme si nový bod s poznámkou A. Synchronizace si vezme jeho snímek a odešle jej. Uživatel před návratem odpovědi opraví poznámku na B. Serverové potvrzení prvního požadavku se vztahuje k A, proto nesmí označit B za už doručené.

potvrditOdeslaniPokudNezmeneno řeší tento případ jednou místní transakcí. Nejprve může připojit přijaté serverId, ale pouze pokud dosud bylo null. Poté porovná localId, stav, čas měření a vlastní obsah s odeslaným snímkem. Shoda nastaví synced a vrátí true. Při neshodě zůstane oprava se známým serverId ve stavu pending_update a vrátí false. Pokud uživatel mezitím smazal, deleted zůstane a nyní může být známé serverové ID použito pro smazání. Fyzicky odstraněný řádek se tímto postupem neobnoví.

U tlaku patří do obsahu obě hodnoty, puls, paže, poloha a poznámka; u HbA1c/váhy číslo a poznámka. Nullable pole mají správnou SQL podmínku IS NULL. Čísla se porovnávají rovností, nikoli tolerancí. Metadata userId, idempotencyKey, serverId, createdAtLocal a updatedAtLocal nejsou součástí porovnání. Kontrola potvrdila tuto výjimku i chování při změně každého porovnávaného pole. Ochrana účtu proto musí působit nad DAO.

Běžné linkServerId má odlišný účel: připojí ID podle localId, zachová stav i čas, ale může přepsat existující serverId. Volající musí vědět, kterou operaci používá; obecné propojení není totožné s podmíněným potvrzením odeslání.

## Dvě fáze smazání

markDeleted uloží deleted a aktuální updatedAtLocal. Řádek ihned zmizí z dotazů historie, ale zůstane ve frontě. Opakované označení stále existujícího řádku znovu zapíše čas. Teprve hardDelete fyzicky odstraní záznam. Varianty podle serverId nebo klíče mohou odstranit všechny duplicitní shody; varianta podle localId zasahuje jediný primární klíč.

Serverový tombstone z v2 feedu znamená informaci o serverovém odstranění. Tyto tabulky nemají isDeleted, proto je k jeho uplatnění připravené fyzické smazání. Samotná DAO metoda však nerozhoduje, zda přijatý tombstone smí přepsat rozpracovaný stav; to musí správně vyřešit volající synchronizace. Opakované fyzické smazání již chybějícího cíle vrátí 0 a nevyvolá další serverový požadavek.

Vyhledání podle serverId nebo klíče zahrnuje i deleted a používá LIMIT 1 bez pořadí. Nelze z něj odvozovat, že nalezený řádek je zobrazitelný v historii, ani který z duplicitních řádků se vybere.

## Oddělení účtů

Uvedené dotazy neobsahují filtr userId. To je doložená vlastnost DAO; sama o sobě nedokazuje zobrazení cizích dat v běžící aplikaci. AccountScope drží současné ID a paměťovou generaci relace. AuthRepositoryImpl při zjištěném přepnutí na jiné uložené ID zastavuje pollery, čistí přihlašovací údaje CGM a volá wipeAllHealthData, poté navazující úklid. wipeAllHealthData v transakci odstraňuje i všechny tři zde popsané historie. Dosud neodeslaná data předchozího účtu se před novým tokenem nepokouší doposlat.

Při prvním známém ID nebo stejném ID se tato větev přepnutí neprovede. Celková bezpečnost závisí i na životním cyklu přihlášení, dostupnosti závislostí a ochraně běžících operací. Těchto 188 kontrol ověřuje DAO; úplný přechod účtů v telefonu ani proces úklidu tím nebyl otestován.

## Časová osa a přesný rozsah důkazu

Diff b13124245d57289ae327d208e848033a4749b9ea ze 29. září 2026 06:22:10 +02:00 přidal ochranu potvrzení do všech tří DAO. Komentář odkazuje na rozhodnutí 28. září; čas rozhodnutí a čas doložené revize se nezaměňují. Tato revize není sama důkazem nasazení. Aktuální stav instalací má [matice vydání](../zmeny/vydani.md).

Ověření používá původní celé třídy DAO, původní tři tabulky i souvislý generated úsek mapování a companionů. Pouze databázový nosič a mixiny s gettery jsou dokumentační. Skutečné knihovny Drift 2.31.0 a SQLite 3.45.3 provedly dotazy v NativeDatabase.memory. Nepoužil se původní _openConnection, šifrování, migrace, data telefonu, HTTP nebo klinické posouzení. Souběh byl napodoben změnou místního řádku mezi pořízením snímku a potvrzením. [Původ a rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-mereni-dao) a [Časová souvislost a meze ověření](../vyvoj/overeni-dokumentace.md#overeni-mereni-dao) dovolují závěr zkontrolovat.

## Přesnost identity a generace

[Celá reference AccountScope](../reference/mobile/ucet-scope.md) a 37 izolovaných kontrol rozlišují ID z cache, uložené ID a generaci relace. Generace je společná v rámci jednoho isolate, cache ID patří instanci. Zvýšení generace samo nemaže ID ani neruší požadavek. Při chybě zápisu může nová cache zůstat odlišná od persistence; při původně null cache a chybě získání preferences se metoda nedostane k porovnání, které zvyšuje generaci. Vyšší přihlašovací vrstva má další ochrany, takže z těchto izolovaných výsledků nelze vyvozovat únik dat v telefonu.
