# Připravit a poprvé spustit vlastní server

[Schéma 0031–0035](../technika/migrace-indexu-alertu-a-snimku-0031-0035.md) rozlišuje historický Alembic upgrade od dnešních ORM deklarací. Přítomnost souborů sama nepotvrzuje skutečný `alembic_version`, indexy ani tabulky konkrétní instance.

[Schéma potravin, korekčních polí a vazeb 0026–0030](../technika/migrace-potravin-korekcnich-poli-a-vazeb-0026-0030.md) rozlišuje povinný extension krok od komentáře „if available“, nullable pole od aplikačního fallbacku a FK od skutečného párování. Samotná přítomnost migrací není důkazem načtené cache, osobní validace ISF nebo provedení na konkrétní instanci.

[Schéma metrik a profilu 0021–0025](../technika/migrace-sacharidu-oura-profilu-a-tlaku-0021-0025.md) rozlišuje přítomnost sloupců, zadané hodnoty, preference zdroje a skutečně získaná data. Programové defaulty nebo tabulka pověření nejsou důkazem připojeného účtu či správné osobní léčby.

Pro rozdíl mezi vytvořením schématu, přenosem měření a výpočtem časové osy viz [migrace wearables a IOB 0006–0010](../technika/migrace-wearables-a-iob-0006-0010.md); jde o statický popis, nikoli nové provedení instalace.

[Schéma výsledků, léčby a profilu 0011–0015](../technika/migrace-reakci-jidel-reportu-lecby-a-profilu-0011-0015.md) rozlišuje vznik tabulek od následných výpočtů a aplikačních validací. Cíle 3.9/10.0 jsou programové defaulty v mmol/l; první spuštění ani existence schématu neprokazují vhodnost osobní léčby.

[Schéma mapování inzulinu a návrhů 0016–0020](../technika/migrace-typu-inzulinu-a-navrhu-0016-0020.md) rozlišuje aktuální mapu pera, zaznamenaný subtype dávky a přijatý plán. Vytvoření tabulek neurčuje skutečný obsah kazety, neaplikuje dávku a nedokládá klinickou validaci.

[Instalační rámec](README.md) · [Konfigurace backendu](konfigurace-backendu.md) · [Samostatný dohled](prvni-dohled.md) · [Aktualizace backendu](../provoz/nasazeni-backendu.md) · [Zálohy a obnova](../provoz/backup-obnova-pruchod.md)

## Doporučená cesta: vzor `deploy/` z repozitáře kódu

Pro první vlastní server použijte vzor ve složce `deploy/` repozitáře [glucobite/glucobite](https://github.com/glucobite/glucobite). Postup krok za krokem je v souboru `deploy/README.md` téhož repozitáře: `.env` z pomocníka `python3 deploy/glucobite.py install`, vlastní kopie `deploy/docker-compose.example.yml` jako `deploy/docker-compose.yml` a `deploy/nginx.example.conf` jako `deploy/nginx.conf`, spuštění, migrace, kontrola, instalační kód prvního správce a zálohy. Pomocník `python3 deploy/glucobite.py nainstaluj --admin-email … --domena …` provede spuštění jedním během (popis níže).

Příkazy vzoru se spouštějí z kořene repozitáře s `-f deploy/docker-compose.yml --env-file .env`. Služby se ve vzoru jmenují `glucobite` (server), `glucobite_db` (PostgreSQL), `nginx` a volitelně `dohled` (profil `dohled`, [samostatný dohled](prvni-dohled.md)). Adresa databáze v `.env` proto míří na `glucobite_db:5432`.

Návod nevyžaduje žádný nový příchozí port. Pokud server instalujete na stroj, který už dříve něco zpřístupňoval, nechte před instalací správce zkontrolovat dosavadní zpřístupnění a pravidla pro příchozí spojení IPv4 i IPv6.

Oddíl „Historický postup“ níže popisuje sestavu autora s vlastním `docker/docker-compose.yml`, která ve veřejném repozitáři není. Pomáhá pochopit start serveru, migrace a vznik prvního správce; novou instalaci veďte podle `deploy/README.md`.

Tento zdrojově ověřený postup je určen správci oddělené instalace. Popisuje dnešní kontejnerovou cestu, její přípravu a kontrolní body. **Čistá instalace na jiné infrastruktuře nebyla v tomto přezkumu provedena.** Projektové záznamy nasazení se vztahují k existující sestavě, nikoli k libovolnému VPS. Přesná podporovaná distribuce Linuxu a verze Docker Engine/Compose nejsou v přečtených deklaracích připnuté; doplní je skutečný instalační protokol, nikoli odhad.

Projektový záznam ze 4. 11. 2026 samostatně popisuje [krátkou zkoušku na Pi 3 B+ a přípravu USB záloh](raspberry-pi-a-usb-zalohy.md). Vychází z větve konfigurace `deploy/`, zatímco tento zdrojový průchod popisuje vlastní sestavu `docker/`; jejich služby, porty a předpoklady neslučujte. Projektově hlášený pokus není novým provedením tohoto průchodu ani úplným ověřením telefonu a obnovy. Nový [projektový pokus na Synology DS224+ z 5. listopadu](synology-nas-zkouska.md) rozšiřuje doklady této větve `deploy/`, nikoli ověření všech kroků zdejší sestavy `docker/`. Pro veřejné rozložení `deploy/` má repozitář od 25. 11. 2026 příkaz `python3 deploy/glucobite.py nainstaluj --admin-email … --domena …` (volitelně `--cert-dir`, ukázka bez spuštění `--jen-ukaz`), který krok 5 návodu serveru provede jedním během: `.env` přes `install` (existující nepřepíše a hned po jeho vzniku vyzve k záloze `.env` mimo server), vlastní kopie vzorů compose a nginx s adresou, složky `data/` a `logs/`, `doctor`, `up -d --build`, práva složek a restart backendu, `alembic upgrade head`, kontrola služeb a HTTPS a na konci instalační kód prvního správce z logu. Adresu s portem (například NAS na portu 8443) odmítne a odkáže na ruční postup. Příkaz `python3 deploy/glucobite.py ssh-jen-klicem` vypne přihlášení do SSH heslem, jen když je v `~/.ssh/authorized_keys` aspoň jeden klíč: zapíše vlastní soubor do `/etc/ssh/sshd_config.d/`, ověří ho `sshd -t`, nastaví časovač, který změnu bez potvrzení přihlášení z druhého okna za 5 minut sám vrátí, a vrátit ji jde i volbou `--vratit`. Obojí je v revizi `a2f4d1a74`, z níž byl 25. 11. 2026 nasazen backend 1.56.6 (dnes je nasazený 1.56.11 ze Sestavy 1.0.0) (`deploy/` není součástí obrazu backendu); dokumentace to nespouštěla.

## Určit prostředí před příkazy

Potřebujete vlastní oddělený Linuxový server nebo VM, přístup správce, Docker s Compose pluginem, Git a Bash, dostatek místa pro DB/data/logy/obrazy/zálohy, vlastní doménu a TLS. Pozdější provozní skripty používají další nástroje jako Python 3, curl, gzip, tar a GNU stat/date; serverová šifrovaná záloha také gpg, rsync a sha256sum. Pro každou vybranou cestu zkontrolujte její skutečné nástroje, oprávnění a plánování.

Získejte oprávněně určenou revizi zdrojů a zaznamenejte lokální rozdíly. Kód je v repozitáři [glucobite/glucobite](https://github.com/glucobite/glucobite) (Sestava 1.0.0 vyšla 8. 12. 2026; otevření repozitáře veřejnosti je samostatná událost); návody serveru na webu ho stahují příkazem `git clone https://github.com/glucobite/glucobite.git` do zvolené složky (například `/opt/glucobite`). Zvolte jedinou cílovou sestavu a před každým zápisem ověřte její Docker context, hostitele a adresář. Pouhá změna Compose project name neizoluje dvě kopie: dnešní soubor má pevná container_name a publikované porty. Pro první zkoušku použijte oddělenou VM bez produkčních dat a bez odchozího přístupu k pacientským účtům či doručovacím službám.

| Vrstva | Současná deklarace | Co z ní nevyplývá |
|---|---|---|
| Backend obraz | Python 3.12-slim, jeden Uvicorn worker, port 8765, uvloop | Přesný digest a úplné vyřešení balíčků; výkonnost na jiném stroji |
| DB | postgres:15-alpine, vlastní trvalý volume | Bezpečná záměna libovolného majoru nebo obnova živého volume pouhým tarem |
| Proxy | nginx:1.30.7-alpine připnutý digestem `@sha256:…` (do 20. 11. 2026 nginx:1.25-alpine), porty 80/443/9443 | Automatické získání certifikátu/domény nebo přítomnost samotného dohledu |
| Závislosti | requirements.txt + requirements-serving.txt | Úplně neměnný lock; část položek je rozsah >= a obrazy používají tagy |
| Aktualizace | scripts/deploy-backend.ps1, alternativní deploy.sh; pro veřejné rozložení `deploy/glucobite.py update` (záloha → obraz stranou → kód → build → migrace → kontrola; volby `--verze`, `--dohled`, `--jen-ukaz`; [reference pomocníka vlastního serveru](../reference/provoz/deploy-glucobite.md)) | Prvotní vytvoření účtů, hostu, secretů, cronu a ověřená obnova |

Nejprve sepište i provozní náklady: datum, poskytovatel/host, kapacita a cena serveru, domény/TLS cesty, druhé kopie a případných doručovacích služeb. V repozitáři není ověřená univerzální cenová nabídka. Přítomnost vlastního domácího serveru nedokládá bezplatný provoz pro jiného čtenáře.

## Připravit vlastní konfiguraci

1. Z bezpečné kořenové `.env.example` odvoďte soukromý kořenový `.env`. Nepřebírejte její CHANGE_ME, soukromé síťové rozsahy ani komentáře o starém živém stavu. Autoritativní jsou [současná pole konfigurace](konfigurace-backendu.md) a jejich skuteční spotřebitelé. Soubor se nepublikuje. Od commitu `59f6a6623` (13. 11. 2026) má vzor zapnuté darování dat a vyplněnou adresu přijímací schránky projektu i kontakt správce; kdo darování nabízet nechce, nastaví `DONATION_ENABLED=false` ([podrobnosti](konfigurace-backendu.md#cfg-be-donation-enabled)).
2. Slaďte `DATABASE_URL` a `DB_PASSWORD`: URL aplikace musí použít stejný databázový účet/heslo, správné jméno kontejnerové služby a DB. Compose nastavuje POSTGRES_PASSWORD z interpolace, zatímco backend dostává své proměnné přes env_file. Změna POSTGRES_PASSWORD v deklaraci sama nepřenastaví heslo již založeného clusteru. [Rozsah inicializačních proměnných oficiálního PostgreSQL obrazu](https://hub.docker.com/_/postgres).
3. Připravte vlastní silný JWT klíč, vědomou volbu seed hesla nebo první registrace s volitelným FIRST_ADMIN_EMAIL a potřebné servisní klíče. Při první registraci současný kód repozitáře navíc vyžaduje jednorázový instalační kód z logu; nová proměnná prostředí pro něj nevzniká. Production guard odmítá některé známé slabé hodnoty, délku hesla správce ale nekontroluje: instalační pomocník `deploy/glucobite.py` odmítne heslo kratší než 12 znaků, při ručním vyplnění `.env` zvolte aspoň 12 znaků sami. Průchod guardu není obecný bezpečnostní audit. Pro původně šifrovaná data při obnově musí zůstat dostupné skutečně použité klíče. Pro novou sestavu jejich vlastní bezpečná správa a ověřená oddělená záloha předcházejí prvním hodnotným datům. [Rozdíl ADMIN_EMAIL, ADMIN_PASSWORD a FIRST_ADMIN_EMAIL](../provoz/prvni-spravce-a-pozvanky.md#vyhrazeny-prvni-spravce) nevytváří automatické ověření schránky.
4. Vyberte skutečný režim účtů a souhlasů podle příslušných kapitol. Veřejná registrace vyžaduje současně další příznaky a rozchází se se study_mode. Poznámky bezpečné šablony o starém placeholder katalogu ani papírovém souhlasu nenahrazují současný stav textů, funkcí a rozhodnutí provozovatele. Dokumentace nedává právní schválení volbě přepínačů.
5. Pro svou doménu upravte v připravované vlastní konfiguraci proxy server_name, cesty certifikátu, Android App Links a relevantní callbacky. Oura výchozí callback s portem 8321 není automaticky dosažitelná adresa dnešního backendu 8765. Slaďte také samostatné adresy resetu hesla, reportu a odesílatelů. Netvrďte, že jediný API_URL přepnul všechny klienty.
6. Určete, které integrační a oznamovací cesty mají vůbec fungovat. Nepřenášejte cizí účty, skutečná zdravotní data ani doručovací webhooky do zkoušky. Obecný model či shadow flag není součást běžného síťového zprovoznění ani nové klinické schválení.

Pro Compose interpolaci má prostředí shellu přednost před --env-file. Před kontrolou tak odstraňte nechtěné nesoulady vlastní konfigurace; nevypisujte veřejně config bez --quiet ani prostředí s tajemstvími. [Pravidla Compose](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/).

<a id="sestavení-a-první-start-v-oddělené-sestavě"></a>
## Historický postup: sestava autora ve složce `docker/`

Tento oddíl popisuje sestavu autora s vlastním `docker/docker-compose.yml`, která ve veřejném repozitáři není; novou instalaci veďte podle `deploy/README.md` (oddíl výše). Příkazy níže jsou **návrh průchodu odvozený ze současných zdrojů**, v dokumentačním přezkumu nebyly spuštěny. Předpokládají již připravený vlastní soukromý .env, proxy, certifikáty a jednoznačně izolovaný host. Nejsou automatickým instalačním CLI.

1. Na serveru v kořeni vlastní kopie ověřte/zajistěte lokální reportové prostředky:

   ```bash
   bash backend/scripts/vendor_report_assets.sh
   ```

   Skript kontroluje připnuté SHA, případně stáhne dva JS prostředky; při chybě skončí před přejmenováním. Očekávání: oba soubory v backend/static/vendor odpovídají zdrojovým pinům. Přístup na CDN je potřebný jen tehdy, když správné lokální prostředky chybí. Startup jejich absenci pouze loguje, proto ji nezaměňujte za blokovanou instalaci.

2. Přejděte na serveru do adresáře `docker` vlastní kopie autorovy sestavy. Veřejný repozitář má ve složce `docker/` jen Dockerfile a skripty bran, Compose soubor ne; ve vzoru `deploy/` odpovídá první kontrole příkaz `docker compose -f deploy/docker-compose.yml --env-file .env config --quiet` z kořene repozitáře.

   ```bash
   docker compose --env-file ../.env config --quiet
   docker compose --env-file ../.env build glucobite
   ```

   Očekávání prvního příkazu je návrat 0 při syntakticky použitelném modelu, druhého vznik obrazu. Syntaxe neprokazuje správné heslo, dostupnost certifikátu ani funkci API. Zaznamenejte digest sestaveného obrazu a skutečné vyřešené závislosti. Při chybě balíčku či vrstvy nejprve řešte konkrétní příčinu; backend ještě nepovažujte za aktualizovaný.

3. Ještě před aplikačním startem připravte data/uploads a logs na hostu a ověřte UID/GID běhového uživatele **výsledného obrazu**. Dockerfile je neváže na číselnou konstantu. Bind mount přepisuje vlastnictví z image. Pomocník fix-prava-data.sh má výchozí 100:101 a podporuje GB_APP_UID/GB_APP_GID; používejte jen ověřená správná čísla. Zachovejte vlastníka souborů *_status.json a *_failures.json pro příslušné hostitelské úlohy. Neřešte vše slepým chown -R ani světově zapisovatelnými právy.
4. V adresáři docker spusťte nejprve databázi (v této sestavě služba `db`, ve vzoru `deploy/` služba `glucobite_db`):

   ```bash
   docker compose --env-file ../.env up -d db
   docker compose --env-file ../.env ps
   ```

   Očekávání: správná DB služba je běžící a healthcheck projde. Není to kontrola schématu aplikace. Při chybném heslu/volume nezakládejte automaticky nový svazek nad hodnotnými daty.

5. Ověřte znovu cílovou DB a teprve potom spusťte aplikaci:

   ```bash
   docker compose --env-file ../.env up -d glucobite
   ```

   Tento krok **zapisuje do DB**: startup čeká na spojení, pod PostgreSQL zámkem provede upgrade head, podmíněný seed a doplnění textů souhlasů. Je-li `users` prázdná, neprázdné `ADMIN_PASSWORD` vytvoří seed správce; prázdná nebo whitespace hodnota seed vypne. Současný kód repozitáře (R3-8) pak vypíše do logu jednorázový instalační kód (`seed.first_admin_setup_token`) a první správce vznikne jen s ním; neprázdné FIRST_ADMIN_EMAIL navíc omezí adresu a při prázdné rezervaci vznikne warning seed.first_admin_unprotected. Starší backend bez R3-8, například historický 1.52.0, kód nevypisoval. Projektová evidence už dokládá nasazení run5 1.53.0 a novějšího 1.54.0; při instalaci ověřte skutečnou verzi své instance podle [přehledu vydání](../zmeny/vydani.md). Novější provozní záznam sám nepotvrzuje průchod první registrací na prázdném serveru. Pak se spustí plánované úlohy. Chybná migrace nebo zapisující seed start zastaví; chyba úložiště či kontrolních prostředků může být jen zaznamenaná. U neprázdné `users` změna `ADMIN_PASSWORD` nevytvoří nového správce ani nezmění existující heslo. Ruční `seed.py` není běžná idempotentní oprava již naplněné DB.
6. Po ověření certifikátů a vlastní proxy konfigurace spusťte proxy:

   ```bash
   docker compose --env-file ../.env up -d nginx
   ```

   Očekávání: dosažitelný správný HTTPS API origin a odpovídající certifikát. Root / dnešní Nginx vrací 404; nečekejte zde Flutter web. Backend je publikovaný pouze na loopbacku 8765. Dohled na 9443 potřebuje ještě vlastní aplikaci a certifikát.

7. Při prázdném `ADMIN_PASSWORD` založte prvního správce, dokud je server dostupný jen z vlastní sítě. V současném kódu repozitáře přečtěte jednorázový instalační kód:

   ```bash
   docker compose --env-file ../.env logs glucobite | grep setup_kod | tail -n 1
   ```

   Očekávání: jeden řádek s kódem `XXXX-XXXX-XXXX-XXXX`; platí jen poslední. Kód zadejte v aplikaci do pole **Kód pozvánky** při registraci prvního účtu. Řádek logu nikam nekopírujte. [Postup, chyby a návrat](../provoz/prvni-spravce-a-pozvanky.md#instalacni-kod). Na backendu bez R3-8 řádek nevznikne.

## Přejímka výsledku

Zkontrolujte bezpečně vybraný startovací výsledek bez zveřejnění pacientských logů, shodu skutečných Alembic hlav se schématem, [liveness/readiness/ops](../provoz/zdravi-serveru.md), storage a plánované úlohy. Alembic číslo není verze backendu; backend_version je samostatné pole autorizovaných ops. Horní HTTP 200 ani status ok nepokrývá všechny dílčí kontroly.

Použijte vlastní syntetický účet: přihlášení, souhlas podle zvoleného režimu, vytvoření a čtení události, synchronizace klienta, upload a následné skutečné dekódování přílohy, report a odvolání odkazu. Žádný test nesmí znamenat skutečné podání léčby nebo odeslání zpráv skutečným uživatelům. Teprve pak připojujte určené vlastní integrační cesty; vždy ověřte nově přijatý čas měření a správnou identitu účtu.

Dohled nasaďte [samostatně](prvni-dohled.md), Android a widget sestavujte podle jejich vlastních postupů. Před provozním převzetím doplňte [zálohu a izolovanou obnovu](../provoz/backup-obnova-pruchod.md) a [matici výpadků](../provoz/vypadky.md). Přejímací protokol obsahuje OS/nástroje/revizi/lokální rozdíly, netajné role adres, image digesty, čas, očekávání a výsledek každého kroku i otevřené chyby. Samotný seznam příkazů není dokončená přejímka.

## Selhání, návrat a aktualizace

Před prvním aplikačním startem lze přípravu ukončit bez migrace aplikace; vytvořené obrazy, soubory a případně DB volume ale už mohou existovat. Po startu postupujte podle skutečné dosažené fáze. Částečně obnovená DB ani nepodařená migrace se neřeší ručním přepsáním čísla revize. Uchovejte původní stav, určete příčinu a připravte řízenou obnovu.

PowerShell deploy je určen existující autorově sestavě: používá pevnou cestu ke složce GlucoBite na serveru autora, pevná jména a před buildem volá bránu i zálohu závislé na kontejnerech. **Není to příkaz pro první vytvoření serveru.** Po úspěšném startu použijte jeho [samostatný aktualizační postup](../provoz/nasazeni-backendu.md). Alternativní deploy.sh má jiná pravidla a omezený návrat starého kódu po liveness chybě; nelze jej vydávat za stejnou cestu. Ani jedna cesta nevrací automaticky DB migrace, uploady, klíče, lokální fronty telefonů nebo vedlejší účinky úloh.

Zdrojové kotvy: Dockerfile/Compose/Nginx, backend/config.py, bezpečná .env.example, main.startup/shutdown, database.wait_for_db, seed, migrations/env.py, startup_migration_lock, fix-prava-data.sh, vendor_report_assets.sh a samostatné deploy skripty. Neproběhl čistý build, start, migrace, deploy, provozní HTTP dotaz ani test obnovy.
