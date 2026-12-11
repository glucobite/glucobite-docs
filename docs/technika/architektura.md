# Architektura a odpovědnost komponent

[Technická příručka](README.md) · [Průchody systémem](pruchody.md) · [Start backendu](start-serveru.md)

Vlastník: správce backendu a klientů. Dokumentované vydání: [snímek V1](../zmeny/vydani.md). Ověření: čtení registrace, kontejnerové sestavy a implementace; nejde o novou zkoušku celé instalace.

GlucoBite má několik samostatných procesů. Android zajišťuje místní ovládání, ukládání a sledování; backend poskytuje účtované API, databázi, výpočty a serverové úlohy. Dohled je další webová aplikace, která čte omezené provozní řezy. Garmin widget má vlastní životní cyklus, omezenou paměť a vlastní cestu párování. Veřejný informační web je samostatný projekt v Astru.

```mermaid
flowchart LR
  Sensor[Cloud senzoru] --> Phone[Android]
  Sensor --> API[Backend FastAPI]
  Pen[NFC pero] --> Phone
  HC[Health Connect] --> Phone
  Phone <--> API
  Watch[Garmin widget] <--> API
  Oura[Oura] --> API
  API <--> DB[(PostgreSQL)]
  API <--> Files[(Uploady a cache)]
  Admin[Dohled] --> API
  Reader[Držitel reportového odkazu] --> API
```

Šipka znamená doloženou cestu dat, nikoli nepřetržitou dostupnost. Například widget potřebuje pro síť zprostředkování telefonu; diagram neznamená vlastní mobilní internet hodinek. Oura vyžaduje připojení účtu a oprávnění, senzor správné přihlašovací údaje a výběr uživatele.

| Komponenta | Vlastní odpovědnost | Co její stav nepotvrzuje |
|---|---|---|
| Android / Flutter a nativní Android | Obrazovky, místní databáze a fronty, NFC, systémová oprávnění, lokální sledování a upozornění; [pořadí startu a obsluhy chyb](../reference/mobile/start-aplikace.md) | Úspěšné uložení na server, doručení dohledu ani podání navržené dávky |
| Backend / FastAPI | Autentizace, autorizace, služby, ORM/repozitáře, report, plánované úlohy | Právě běžící službu na telefonu nebo zvuk alarmu |
| PostgreSQL | Trvalé záznamy, vazby, migrace a koordinační zámky | Zálohu příloh nebo obnovitelnost šifrovaných údajů bez klíčů |
| Souborové úložiště | Dokumenty/fotografie a reportová cache podle příslušné služby | Databázovou konzistenci a kompletnost zálohy |
| Nginx | Vstupní síťová cesta, TLS a pravidla přístupu podle konfigurace | Věcnou správnost odpovědi backendu |
| Dohled / samostatné FastAPI a šablony | Stav systému, zdrojů, pacientských přenosů, verzí a provozních potvrzenek | Klinickou účinnost, kompletní pacientský deník ani vzdálený test alarmu |
| Garmin / Monkey C | Příjem přehledu, odesílání dostupných vzorků, místní zobrazení a fronta | Čerstvá serverová data, když není spojení |
| Informační web / Astro | Veřejné informační stránky | Běh pacientského API nebo automatické publikování těchto pracovních dokumentů |

## Vrstvy serveru

Router převádí HTTP požadavek na službu a připojuje závislosti pro účet, souhlasy a databázovou relaci. Pydantic schéma určuje smlouvu přijatých a vydaných polí. Služba řeší pravidlo a koordinuje repozitáře; repozitář vytváří dotaz. SQLAlchemy model popisuje aktuální mapování a Alembic jeho postupné změny. Ne každá trasa používá všechny vrstvy stejně: velká část reportového sestavení je přímo v reportovém routeru.

Databázová závislost `get_db` otevírá a uzavírá relaci. Sama neprovádí automatický commit. O potvrzení zápisu rozhoduje konkrétní cesta. Proto HTTP chyba a rollback nemusí mít stejný význam napříč všemi endpointy; rozhodující je popis příslušného API.

Většina routerů se registruje pod `/api/v1`. Veřejné reporty, zdravotní kontroly, interní dohled a stav modelu mají vlastní cesty. Úplný inventář je v [API referenci](../api/README.md). Interní router dohledu a router modelu se importují s izolací selhání: aplikace může nastartovat bez nich. Jejich nepřítomnost proto nelze vyloučit samotnou zelenou liveness kontrolou.

## Trvalá a dočasná paměť

Restart nevymaže databázi ani připojený adresář dat. Vymaže však paměťové čítače procesu, některé cache, deduplikační evidence a stav registru úloh. Reportová fronta a jednotlivé klientské fronty mají vlastní pravidla; viz [reporty](reporty.md), [synchronizace](synchronizace.md) a [widget](garmin-widget.md).

Referenční kontejner spouští jediného pracovníka Uvicornu. Aplikační PostgreSQL advisory zámky omezují některé souběhy mezi procesy, ale nedělají ze všech paměťových stavů sdílenou databázi. Přidání dalších pracovníků proto není doložený bezpodmínečně kompatibilní způsob škálování.

## Sestava v repozitáři

`docker/docker-compose.yml` obsahuje backend, PostgreSQL 15 a Nginx. Backend je z hostitele publikován na loopbacku portu 8765; databáze nemá zveřejněný hostitelský port. Nginx publikuje 80, 443 a 9443. Dohled má vlastní nasazovací sestavu.

Obraz backendu vychází z Pythonu 3.12 slim, instaluje základní a serving závislosti, běží jako uživatel `glucobite` a používá `/app` jako pracovní adresář. Uploady a logy jsou připojeny z hostitele; databáze používá pojmenovaný svazek. Připojení celého adresáře `docs` pouze pro čtení slouží i modelovým manifestům. Neznamená veřejný webový přístup ani schválení publikace všech jeho souborů.

Zdrojové kotvy: `backend/main.py`, `database.py`, `config.py`, `models/__init__.py`, `docker/Dockerfile`, `docker/docker-compose.yml`; podrobné otisky jsou v neveřejném manifestu.
