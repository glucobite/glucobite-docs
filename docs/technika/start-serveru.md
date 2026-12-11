# Start, databáze a ukončení serveru

[Prvních pět migračních kroků](migrace-zaklad-0001-0005.md) odlišuje počáteční vytvoření tabulek od současného výběru revizí, startup zámku a následného seedu.

[Architektura](architektura.md) · [Provozní kontroly](../provoz/zdravi-serveru.md) · [Reference životního cyklu](../reference/backend/zivotni-cyklus.md)

Vlastník: správce backendu. Vydání: [snímek V1](../zmeny/vydani.md). Ověření: statický průchod skutečným startup a shutdown kódem; produkční proces nebyl spuštěn ani restartován.

## Pořadí spuštění

1. Import sestaví nastavení, databázový engine, logování, middleware a registrované routery. Povinné nebo rozporné nastavení může zastavit start už zde.
2. Startup prověří skutečný zápis, přečtení a odstranění zkušebního souboru v upload adresáři. Výpadek se zapíše do logu; tato kontrola sama start nezastaví.
3. Ověří přítomnost lokálních reportových prostředků a katalog souhlasů. Zachycená chyba se loguje, start pokračuje.
4. Čeká na databázi pomocí `SELECT 1`, standardně nejvýše deset pokusů. Mezi neúspěšnými pokusy čeká 1, 2, 4, 8, 16, 30, 30, 30 a 30 sekund, celkem 151 sekund čekání plus trvání pokusů. Poslední chyba ukončí start.
5. Získá blokující PostgreSQL zámek pro migraci a seed. Dokud jej drží jiná instance, čeká; tento helper nemá vlastní časový limit.
6. Spustí `alembic upgrade head` v pracovním vlákně. Alembic použije vlastní databázové připojení, zatímco zámek zůstává na samostatném připojení. Aplikace zabrání přenastavení svého logování migrační konfigurací.
7. Pokud v tabulce uživatelů existuje alespoň jeden řádek, celý seed přeskočí. Na prázdné tabulce rozhoduje `ADMIN_PASSWORD`: neprázdná hodnota vloží počátečního administrátora, jeho kategorie, jídla a aliasy; prázdná nebo whitespace hodnota zapíše jen důvod přeskočení a DB nemění. Současný kód repozitáře (R3-8) potom vytvoří jednorázový [instalační kód](../reference/backend/instalacni-kod.md), zapíše ho jednou do logu a správcem se stane první registrace s tímto kódem. Doložený backend 1.52.0 kód nevytváří; tam se správcem může stát první registrace bez kódu. Změna `ADMIN_PASSWORD` po vzniku uživatele sama nemění existující heslo ani roli.
8. Ještě pod migračním zámkem porovná verze textů souhlasů a při výhradně chybějících očekávaných řádcích je podmíněně doplní. Jiný zaznamenaný nesoulad automaticky neopravuje. Běžná chyba této kontroly se loguje a umožní pokračovat; vnější zrušení asynchronní úlohy propaguje. [Podmínky zápisu, časový limit a vyšší aktivní verze](../provoz/souhlasy-pri-startu.md).
9. Uvolní zámek a založí plánované asynchronní úlohy. Nakonec zapíše dokončení startu.

Selhání migrace nebo naplnění počátečních uživatelských dat se v tomto pořadí nepřekryje pokračováním do běžného provozu. Samostatná kontrola katalogu souhlasů má výše uvedené zacházení s chybou; není totožná s počátečním seedem uživatelů. Samostatný ruční `seed.py` ovšem volá vložení přímo, bez kontroly prázdnosti a bez startup zámku; není to příkaz pro běžnou opravu existující databáze.

[Migrační řetězec wearables 0077–0085](migrace-wearables-a-reportu.md) navazuje konkrétními funkcemi upgrade/downgrade, defaulty a ztrátami dat. Existence guard v jednotlivé migraci kontroluje jméno objektu, nenahrazuje vnější koordinaci nebo obnovu.

[Řetězec jídel a bolusu 0095–0100](migrace-jidla-a-bolusu-0095-0100.md) dokládá guardy, defaulty a downgrade. Migrace nejsou výpočet nebo přestavba historie.

## Koordinace souběhu

| Zámek | Životnost | Chování při obsazení |
|---|---|---|
| Přepočet jednoho uživatele a druhu | Samostatné databázové spojení, ruční uvolnění v `finally` | Vrátí `False`; volající musí práci přeskočit nebo nahlásit souběh |
| Jeden běh scheduleru | Samostatné spojení podle registrovaného jména | Vrátí `False`; standardní smyčka nepouští druhý současný běh |
| Vazba dávka–jídlo nebo dávka–návrh | Aktuální transakce služby | Nečekající pokus; zámek skončí commitem nebo rollbackem |
| Sestavení protokolu konkrétního jídla | Aktuální transakce | Čekající zámek; konec transakce jej uvolní |
| Startovní migrace a seed | Samostatné spojení | Čeká do získání, explicitně uvolní na konci |

Zámky používají PostgreSQL. SQLite test nepředstavuje ověření jejich skutečné izolace. Nečekající zámek scheduleru brání překryvu; sám nezaručuje, že jiný proces neprovede další běh krátce po uvolnění.

## Ukončení

Server nastaví příznak zastavení a probudí čekající smyčky. Po dvousekundové prodlevě dá krátkým evidovaným úlohám pět sekund na dokončení. Zbylé zruší a čeká nejvýše dalších pět sekund. Schedulerům pak poskytne jednu sekundu a případně další sekundu po zrušení. Nakonec se pokusí o finální odeslání serverové chybové telemetrie s limitem tří sekund a uvolní databázový engine.

Tyto lhůty jsou hranice jednotlivých čekání, nikoli záruka dokončení každého rozpracovaného úkolu. Zrušená či neukončená úloha se nemá vydávat za úspěšně doručený výsledek. Výpočet reportu, klientské fronty a dlouhé přepočty mají své další mechanismy.

Zdrojové kotvy: `backend/main.py`, `database.py`, `seed.py`, `migrations/env.py`, `utils/db_locks.py`, `utils/tasks.py`.

[Plánovaný sběr](sber-planovane-ulohy.md) rozepisuje Dexcom, Libre a Oura/Garmin: první průchod ihned, další po práci a intervalu, přeskočení obsazeného zámku a rozdíl počtu pokusů od přijatých měření. [Pravidelný úklid](uchovani-a-uklid.md) používá samostatný Bash spouštěč a má jiná transakční pravidla.

[Plánované přepočty a monitory](prepocty-monitory.md) doplňují přesné čekání 12 h / 5 min / 1 h a odlišné zacházení s dílčím selháním. Obsazení per-user zámků Recalc je odlišné od chyby výpočetní služby.

[Společný validační handler a české hlášky](../api/validacni-chyby.md) mají samostatný rozbor včetně 86 kontrol původních pomocníků a vybraného těla handleru. Potlačení horní value neodstraňuje automaticky stejné údaje z detail.input.

## Nová registrace darování dat

Současný startup má čtrnáct volání start_scheduler. Přibylo donation_export_monitor, očekávané také v registru provozních úloh, se samostatným databázovým zámkem (4204, 13). Telemetrický flush v této mapě zámků není. Samotné založení úlohy neprokazuje vykonání tiku: monitor nejprve čeká dvacet minut; vypnuté donation_enabled mu dovolí vykázat úspěšný tik s nulou zpracovaných uživatelů. Nový blok importu a startu zachytí běžnou chybu a zaloguje její typ. Neodmítá návrat None ze start_scheduler. Router darování je registrovaný bez ohledu na výsledek budoucího tiku. Tyto změny byly doloženy zdrojovým kódem, bez dalšího spuštění serveru.
