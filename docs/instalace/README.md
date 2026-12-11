# Vlastní instalace: předpoklady a hranice

[Hlavní rozcestník](../README.md) · [Architektura](../technika/architektura.md) · [Konfigurace backendu](konfigurace-backendu.md) · [Provoz](../provoz/README.md)

Vlastník: správce sestavení. Vydání: [snímek V 1](../zmeny/vydani.md). Aktuální kód obsahuje sestavu pro konkrétní vlastní server, samostatný dohled, Android a Garmin Connect IQ. **Úplná přejímka libovolné nové infrastruktury zde není doložena.** Projekt nově popisuje krátkou zkoušku na skutečném Pi 3 B+ se syntetickými daty; [rozsah Raspberry Pi a USB pokusu](raspberry-pi-a-usb-zalohy.md) odděluje sestavení a aktualizace od neověřeného telefonu, skutečné flashky a úplné obnovy. Novější projektový záznam z 5. listopadu popisuje také [omezenou zkoušku Synology DS224+ se 2 GB](synology-nas-zkouska.md); odděluje běh backendu se syntetickými daty od neověřeného telefonu, Tailscale a úplné obnovy. Následující předpoklady vycházejí z kódu a určují, co musí instalační zkouška skutečně splnit.

Projděte [první serverový start](prvni-server.md), [samostatnou přípravu dohledu](prvni-dohled.md), [sestavení a instalaci Androidu](android.md) a [sestavení a nahrání widgetu](garmin-widget.md). Jsou to oddělené zdrojově ověřené postupy s vlastními předpoklady a kontrolou výsledku. Nenahrazují dosud neprovedenou čistou instalační zkoušku serveru, dohledu a widgetu na skutečné sestavě. Projektová zkouška obnovy z 9. 11. 2026 sice ve Zkušebně nainstalovala server podle `deploy/README.md`, ale s vymyšlenými daty, bez nginx, dohledu a telefonu ([obnova](../provoz/obnova.md)). Pro sestavení APK veřejným postupem uvádí projekt zkoušky na čistých Windows 11 z 11. a 12. 11. 2026 ve virtuálním počítači; první z nich podle zprávy commitu provedl agent. Další projektová zkouška z 13. 11. 2026, kterou podle zprávy rovněž provedl agent ve virtuálním počítači, prošla postup od nuly a aplikaci spustila jen v emulátoru. Rozsah a meze popisuje [Android postup](android.md). Pro widget a ciferník uvádí projekt průchod veřejného skriptu `scripts/sestav-hodinky.ps1` ([reference skriptu](../reference/garmin/sestav-hodinky.md)) od nuly z 13. 11. 2026 ve virtuálním počítači až po sestavení pro jediný model; nahrání do hodinek, párování ani výběr ciferníku zkouška nepokryla ([postup widgetu](garmin-widget.md)).

## Co si připravit

| Oblast | Nutný podklad | Proč |
|---|---|---|
| Zdrojový snímek | Oprávněně získaná konkrétní revize, soupis lokálních změn a verze komponent | Samotná čísla v aplikaci neidentifikují všechny zdrojové soubory. |
| Server | Linuxové prostředí pro doložené kontejnery a shellové provozní skripty | Windowsový pracovní počítač autora není cílový server. |
| Databáze | PostgreSQL podle sestavy, přístupová URL a trvalý svazek | SQLite nenahrazuje PostgreSQL advisory zámky a synchronizační transakční pořadí. |
| Doména a TLS | Vlastní doména, dosažitelnost a správné certifikáty | V Nginxu jsou přímo názvy domény, cesty k certifikátům a síťové rozsahy. |
| Tajemství | Vlastní hesla, JWT a oddělené servisní/šifrovací klíče | Ukázkové řetězce nejsou hotová konfigurace; obnovitelnost závisí na uchování klíčů. |
| Úložiště | Zapisovatelné datové a logové adresáře podle skutečného uživatele kontejneru | Bind mount překryje oprávnění adresáře z image. |
| Volitelné zdroje | Vlastní senzorové účty, Oura registrace a další oprávnění | Přítomnost integrace v kódu nezajistí oprávnění nebo přístup k cizí službě. |
| Klienti | Vlastní adresy připojení a distribuční identita | Vestavěné adresy, deep linky, párování a podpisy musí souhlasit s instalací. |

Kód mobilní aplikace, serveru a dohledového centra je v repozitáři [glucobite/glucobite](https://github.com/glucobite/glucobite) pod licencí GNU AGPL-3.0-or-later, widget a ciferník pro hodinky Garmin v repozitáři [glucobite/glucobite-garmin](https://github.com/glucobite/glucobite-garmin) pod licencí GNU GPL-3.0-or-later (podrobně [práva a licence](../vyvoj/prava-a-licence.md)). Návody serveru na webu stahují kód příkazem `git clone https://github.com/glucobite/glucobite.git`. Sestava 1.0.0 vyšla 8. 12. 2026; otevření repozitářů veřejnosti je samostatná událost a repozitáře jsou veřejné až od něj. Veřejné repozitáře obsahují jen schválenou část zdrojů; tato dokumentace netvrdí, že je v nich celý strom, ze kterého vychází.

U mobilu rozlišujte obecnou mez pubspecu od současného zámku závislostí: ten vyžaduje Dart >=3.12.0 <4.0.0 a Flutter >=3.44.0. Přesná revize Flutter SDK není v mobilních souborech připnutá; připravené veřejné CI a veřejný návod sestavení uvádějí Flutter 3.44.1. Podpisová šablona navíc nemá být převzata podle nepřesného komentáře o základu relativní cesty; [Android postup](android.md#podpis-a-pripojeni) vysvětluje skutečný modul Gradle a vlastní jednoznačnou cestu ke keystoru.

## Doložené stavební vrstvy serveru

`docker/Dockerfile` má přípravnou a běhovou vrstvu Pythonu 3.12 slim. Instaluje `backend/requirements.txt` a `requirements-serving.txt`; do výsledku kopíruje balíčky a zdroje backendu. Systémové knihovny zahrnují podporu vykreslování PDF a numerických balíčků. Běhový příkaz je jeden Uvicorn worker na portu 8765 se smyčkou uvloop.

V deklarovaných závislostech jsou FastAPI 0.116.2, SQLAlchemy 2.0.28, asyncpg 0.29.0, Alembic 1.13.1, Pydantic 2.6.3 a serving LightGBM 4.6.0. Část dalších položek používá dolní mez `>=`; obrazy jsou uváděny tagem, nikoli digestem. To není plně neměnný závislostní zámek: reprodukovatelné sestavení musí zaznamenat skutečně vyřešené verze a otisky obrazu. Tento seznam popisuje repozitář, není doporučením nejnovějších verzí.

`docker/docker-compose.yml` definuje backend, `postgres:15-alpine` a nginx; je to `nginx:1.30.7-alpine` připnutý digestem `@sha256:…` (commit `f838dd1ad`, 20. 11. 2026, bezpečnostní chyby NGINX2Root), stejný obraz jako ve vzoru `deploy/docker-compose.example.yml` (dřív `nginx:1.25-alpine`). Na starý obraz ve vlastní kopii compose upozorní `python3 deploy/glucobite.py doctor`. V repozitáři od 25. 11. 2026 ho `python3 deploy/glucobite.py doctor --oprav` po potvrzení `a` opraví: přepíše jen řádek `image:` u nginx podle vzoru, předtím uloží zálohu `deploy/docker-compose.yml.bak-<čas>`, po zápisu ověří, že se změnil právě jeden řádek (jinak vrátí zálohu), a spustí `up -d nginx`. `update` u terminálu opravu nabídne sám, bez terminálu jen upozorní. Vzor `deploy/nginx.example.conf` v repozitáři od 26. 11. 2026 zjišťuje adresu backendu průběžně (vnitřní DNS Dockeru v direktivě `resolver` a proměnná `$gb_backend` v `proxy_pass`). Starší kopie `deploy/nginx.conf` ji zjistí jen při startu nginx, a když se kontejnery databáze a backendu vytvoří znovu (například po změně hesla databáze), vrací chybu 502. `doctor` takovou kopii hlásí a `doctor --oprav` ji po potvrzení `a` upraví na místě: uloží zálohu `deploy/nginx.conf.bak-<čas>`, v kontejneru spustí `nginx -t`, při chybě vrátí původní soubor a jinak restartuje nginx. `update` po `up -d` nginx sám restartuje, dokud je kopie stará. `doctor` navíc ověří, že se backend připojil k databázi (`/api/health/live` uvnitř kontejneru backendu; 503 znamená nesouhlasící heslo v `.env` a v databázi nebo nedostupnou databázi), a když backend vůbec neodpovídá, hledá v posledních 50 řádcích jeho logu `password authentication failed`. U zastaveného kontejneru radí spustit `up -d`, u kontejneru, který se restartuje dokola, ukáže jeho log. Když stojí právě kontejner backendu, pomocník v repozitáři od 1. 12. 2026 ani u kontroly spojení s databází neradí zkusit to za minutu, ale nejdřív spustit backend podle řádku `CHYBA` a pak znovu `doctor`. Hlášky pomocníka a opravu nginx podle changelogu 1. 12. 2026 ověřila zkouška ve virtuálním stroji; changelog tyto změny řadí k backendu 1.56.7, který projekt nasadil 2. 12. 2026; na serveru projektu se po nasazení vyměnila i konfigurace nginx. Pomocník a vzory v `deploy/` nejsou součástí obrazu backendu, vlastní server je dostane aktualizací repozitáře. Backend načítá kořenový `.env`; Compose interpoluje heslo databáze z předaného prostředí. Databáze má samostatný svazek, backend data/logy z hostitele. Nastavení limitů zdrojů v souboru není výkonnostním testem na libovolném hostiteli.

## Pořadí přípravy oddělené sestavy

1. Připravte vlastní pracovní kopii zdrojů a zaznamenejte revizi. Z bezpečné `.env.example` odvoďte vlastní nastavení podle [všech 67 polí Settings](konfigurace-backendu.md); doplňte i samostatné proměnné pro e-mail, logy a další vybrané funkce. Skutečné soukromé konfigurace autora nejsou vzor k převzetí.
2. V nové sestavě slaďte DB URL a DB heslo, vlastní porty, doménu, callbacky a TLS. Nahraďte projektové síťové rozsahy dohledu svými. Ověřte UID/GID běhového uživatele a práva připojených adresářů.
3. Z adresáře `docker` zkontrolujte syntaxi a vyřešení Compose bez výpisu tajemství:

   ```bash
   docker compose --env-file ../.env config --quiet
   ```

   Předpoklad: Docker Compose je nainstalován a vstupní soubory existují. Očekávání: návratový kód 0; neprokazuje dosažitelnost DB, správnost klíče nebo certifikátu.

4. V oddělené sestavě sestavte obraz a spusťte nejprve DB. Spuštění backendu provádí [migrace a seed](../technika/start-serveru.md); nejde o neškodnou čtecí kontrolu. Před jeho spuštěním musí být cílová databáze jednoznačně určena.
5. Zkontrolujte log startu, revizi schématu a [všechny tři provozní kontroly](../provoz/zdravi-serveru.md). Ověřte vytvoření správce a přihlášení. Naplňte syntetický účet a projděte uložené události, odvozené výsledky a report.
6. Připojte samostatný dohled s jeho vlastním účtem a servisním klíčem. Ověřte přístupové sítě, TLS, přihlášení, vypršení relace a čtení skutečné verze serveru.
7. Teprve proti ověřené vlastní adrese zkoušejte nově sestavený klient a widget. Ověřte [matici výpadků](../provoz/vypadky.md), aktualizaci stejného podpisu a [obnovu](../provoz/obnova.md).

Tato posloupnost je rámec přejímací zkoušky. Konkrétní plně reprodukovaný instalační záznam musí obsahovat OS, nástroje, efektivní netajnou konfiguraci, digesty obrazů, očekávání a výsledek každého kroku. Dosud chybějící běh nelze nahradit tím, že existuje nasazovací skript.

## Konkrétní překážky přenosu

Nginx obsahuje projektovou doménu, cesty certifikátů a soukromé síťové allowlisty. Oura callback má v kódu jiný výchozí port než backend. Password reset a crash report mají samostatné výchozí adresy/odesílatele mimo Settings. Compose i provozní skripty používají pevná jména kontejnerů. Android App Links navíc váže doménu, identifikátor balíčku a otisk podpisu; změna jedné části musí být vyzkoušena jako celek.

Tyto vazby jsou důvodem konkrétní konfigurační a sestavovací kontroly. Není doloženo, že pouhé zkopírování Compose a změna jednoho `API_URL` vytvoří kompletní vlastní instanci. Sestavení v prohlížeči pro GlucoBite rovněž není tímto zdrojovým stromem doloženo jako hotová služba.

Zdrojové kotvy: `docker/`, `backend/config.py`, bezpečná `.env.example`, `nginx/nginx.conf`, `backend/routers/password_reset.py`, `backend/routers/crash_report.py` a implementace párování a klientských adres.

- [Konfigurace dohledového centra](konfigurace-dohledu.md) — všech 30 polí, deset proměnných prostředí a šest tajných podkladů.

- [Pevná pravidla dohledu](pravidla-dohledu.md) — úplný katalog zdrojových konstant a map, oddělený od nastavení procesu.

[Sestavení a instalace GlucoBite Face](garmin-cifernik.md) — šest modelů, společná podpisová identita s widgetem, brány a meze skriptu, evidence a následné ověření zařízení.

[Aktualizace existujícího backendu z PowerShellu](../provoz/nasazeni-backendu.md) má vlastní předpoklady, změnové brány a vyhodnocení. Není náhradou prvotního založení instance nebo zkoušky obnovy.
