# Garmin: co dohled ví o metrikách a odmítnutých vzorcích

**Výpočtové identity:** `CALC-GARMIN-METRIC-FRESHNESS` — Stáří metrik a souhrnný Garmin stav; `CALC-GARMIN-REJECT-COUNTER` — Procesní počet odmítnutých Garmin vzorků.

[Technika](README.md) · [Reference 22 symbolů](../reference/backend/garmin-dohledove-metriky.md) · [Systém](../dohled/system.md) · [Pacienti](../dohled/pacienti.md) · [Čerstvost připojených účtů](dohled-server-ingest-chyby.md)

Hodinky mohou posílat kroky dál, i když se přestal obnovovat tep nebo jiná metrika. Dohled proto čte časy každé metriky zvlášť. Vedle toho ukazuje, zda server některé vzorky při parsování odmítl. Oba ukazatele jsou provozní: nehodnotí zdravotní stav člověka, nenavrhují inzulin a samy neposílají pacientský alarm. Vlastník kapitoly je vývoj Garmin integrace a dohledu; [matice vydání](../zmeny/vydani.md) odlišuje kód od nasazení.

## Které časy se hledají

Pevný registr obsahuje tep, stres, Body Battery, kroky, kalorie, vzdálenost, patra, aktivní minuty, dechovou frekvenci, klidový tep a SpO₂. Jeho sada odpovídá jedenácti povoleným metrikám batch endpointu. Pořadí v dohledu je vlastní; chybějící metrika se nevynechá, dostane viditelný neznámý stav.

Novější vzorky se čtou z tabulky garmin_ciq_samples podle dvojice účet–zařízení a metriky. Kvůli kompatibilitě se zároveň čtou čtyři sloupce starší garmin_realtime_readings: tep, Body Battery, stres a kroky. Do jejich maxima vstupují pouze řádky, kde konkrétní hodnota není NULL. Nula kroků je známá hodnota, nikoli chybějící metrika. Z obou větví vyhraje novější čas.

Nejprve je nutné objevit zařízení. První dotaz vezme všechny Garmin CIQ tokeny, včetně odvolaných, protože po nich může zůstat historie. Každému známému vlastníkovi tokenu přidá kompatibilní identitu legacy a případné device_id. Druhý dotaz doplní dvojice účtů a zařízení, které mají vzorek v posledních 30 dnech. Nejde o seznam dnešních aktivních připojení; ten obstarává jiná služba.

Teprve pro nalezené dvojice se hledají jednotlivá maxima, bez dolního časového omezení. Starší než 30denní vzorek lze tedy nalézt, pokud je jeho zařízení stále v seznamu. Naopak starší zařízení bez odpovídajícího tokenového device_id a bez nedávného zápisu se do hledání nedostane. **Neznámá metrika v této sondě není důkaz, že v celé historii nikdy neexistovala.** Syntetický vzorek tepu starý 40 dní pod osiřelým device_id se nedohledal, zatímco stejně staré kalorie pod známou identitou legacy ano.

Filtr účtu je volitelný: None znamená platformu, neprázdný seznam konkrétní účty a prázdný seznam okamžitě jedenáct neznámých hodnot bez SQL. Dvě objevovací query doplňuje jedenáct dotazů na každý pár a čtyři kompatibilní dotazy. Pro tři páry tedy jde o 39 dotazů. Tato struktura cílí na prefix indexu; dokumentační kontrola neměřila skutečný plán ani rychlost PostgreSQL.

Helper sám nemá savepoint nebo záchyt SQL chyby. Izolaci musí dodat jeho volající, například platformní `_probe`. Nečte soukromou konfiguraci, nevytváří vlastní databázové spojení a do tabulek nezapisuje.

## Prahy jednotlivých metrik

| Metriky | Ještě ok při stáří | Degraded nad | Stale nad |
|---|---:|---:|---:|
| SpO₂ | 36 hodin | 36 hodin | 72 hodin |
| Ostatních deset metrik | 90 minut | 90 minut | 180 minut |

Porovnání je přísné `>`: přesně 180 minut u průběžné metriky je ještě degraded, teprve větší stáří je stale. Naivní čas se vyloží jako UTC. Pro zobrazení se stáří omezí nejméně na nulu a zaokrouhlí na jedno desetinné místo, klasifikace však proběhne před zaokrouhlením. Stáří 10800,04 sekundy proto už má stale, přestože číslo ukáže 10800,0.

Budoucí čas se v SQL neodfiltruje; metrický řádek dostane stáří nula, ale ponechá původní budoucí čas posledního vzorku. Zelený stav tak není ověřením synchronizace hodin. Samostatný klasifikační helper navíc nevaliduje libovolné nekonečné nebo NaN vstupy; běžná cesta připravuje věk z časových objektů.

U denních počítadel, například kroků, posílá widget čas aktuálního čtení, a proto jsou zařazena do průběžné kadence. To, že samotná hodnota představuje denní součet, z ní nedělá denní časový práh. Přesné jednotky a validace přijímané hodnoty patří do kontraktu příjmu; tato služba zkoumá pouze čas.

## Jak vzniká stav celého řádku

Souhrn ignoruje unknown_metric při výběru nejhoršího stavu. Pokud není známá žádná metrika, vrací not_instrumented a neznámý čas. Pokud nějaká známá je, stav a freshness převezme z nejhorší známé položky. Čas a stáří naproti tomu převezme z nejnovější známé položky.

Například tep starý přes tři hodiny a kroky před minutou dají stale, ale poslední čas odpovídá krokům před minutou. Tyto údaje si neodporují: stav popisuje nejslabší známou metriku, čas poslední známý přítok. Seznam stale klíčů výslovně jmenuje staré položky; degraded ani neznámé metriky se do něj nedostanou.

Pacientská služba používá vlastní kotvu vysvětlení a převod výsledného stavu do svých kategorií. Karta podílu čerstvých účtů navíc používá nejstarší známý čas a jediný Garmin práh. Tři kontexty proto nelze sloučit do jedné definice „Garmin je čerstvý“. [Čerstvost účtů](dohled-server-ingest-chyby.md) uvádí konkrétní příklad se SpO₂.

## Co počítá odmítnutí serverem

Batch router po parsování metrik a aktivit předá mapu důvodů do procesního čítače. Děje se to **před zápisem přijatých položek do databáze**. Počet dávek tedy není počet potvrzených databázových commitů. Čítač také neměří všechny chyby autentizace nebo HTTP požadavků, které se k tomuto místu nedostanou.

Každé zavolání zvýší počet dávek a nastaví čas poslední dávky. Kladné počty podle důvodů se sčítají. Důvod activity_dup_in_batch je informativní deduplikace, při které vyhrává pozdější záznam téže aktivity: zůstává vidět v by_reason, ale nevstupuje do ztrátového total a neobarví stav jako rejecting.

| Stav čítače | Přesný význam |
|---|---|
| unknown | Od resetu nebylo zaznamenáno žádné volání record. |
| ok | Byla zaznamenána alespoň jedna dávka a součet ztrátových důvodů je nula. |
| rejecting | Od resetu se zaznamenal alespoň jeden ztrátový důvod. |

Stav nemá klouzavé okno ani automatické zotavení po dobré dávce. Jediné odmítnutí zůstane rejecting až do resetu nebo restartu procesu. Parametr now funkce snapshot výsledek nestárne a v současném kódu se nepoužívá. Restart naopak smaže historii a obnoví unknown. Výchozí Dockerfile spouští jeden worker; při více procesech by každý měl vlastní čítač, nikoli automaticky společný součet.

Mapa unknown_metrics přidává jména neznámých metrik, odděleně od součtu důvodů. Sama nezvyšuje total: běžný router musí zároveň předat odpovídající unknown_metric důvod. Jména se ořezávají na 40 znaků. Pamatuje se nejvýše 50 různých konkrétních jmen, další se slučují do `_other`; mapa tak může mít 51 položek. Dvě dlouhá jména se stejnými prvními 40 znaky také splynou. Mapa by_reason nemá tento limit počtu klíčů.

Snapshot vrací kopie map pod zámkem. Důvody se řadí abecedně, neznámé metriky sestupně podle četnosti a při shodě podle jména. Record, snapshot i veřejný reset sdílejí zámek. Kontrola čtyř vláken po sto přičteních dala přesně 400 dávek a 400 ztrát; nedokládá však sdílení mezi různými procesy.

## Chyby čítače a interpretace

Počty se převádějí pomocí int. Neplatné texty, None a nekladné hodnoty se přeskočí; desetinný počet se může zkrátit a True se chová jako jedna. Běžný parser poskytuje celá čísla. Samotný helper nepokrývá všechny možné chyby libovolného vstupu: například převod nekonečna vyhodí OverflowError a neplatná mapa AttributeError. Počet dávek už přitom může být zvýšený.

Router má kolem čítače vnější try/except, aby taková diagnostická chyba nezrušila zpracování dávky. Nejde o doklad, že byl takový vadný vstup v provozu pozorován. Je to mez tvrzení, že helper nikdy nevyhazuje. Moduly žádné uložené vzorky neodstraňují a samotný odmítací čítač nemění semafor čerstvosti nebo pravidla inzulinu.

## Ověření

Dva původní moduly prošly 82 kontrolami. Datové dotazy běžely nad syntetickou SQLite databází pouze v paměti a s výslovnými náhradami modelů. Pro PostgreSQL byla ověřena sestavená podoba dotazů, nikoli provoz, transakce nebo výkon. Čítač byl samostatnou instancí dokumentačního procesu. Skutečná zařízení, tokeny, pacientská data, síť a běžící backend nebyly použity ani změněny. Všechny časové prahy jsou pravidla implementace, bez tvrzení o klinické validaci.
