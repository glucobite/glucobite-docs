# Co ověřují testy a jak číst jejich výsledek

[Vývoj](README.md) · [Životní cyklus serveru](../technika/start-serveru.md) · [Obnova](../provoz/obnova.md) · [Platnost dokumentace](../zmeny/vydani.md)

Vlastník: správci jednotlivých komponent. Platnost: zdrojový snímek V1; kontrola testovací konfigurace 7. října 2026; veřejné CI a soubory veřejného repozitáře porovnány 10. prosince 2026 (tag `sestava-1.0.0`). Následující příkazy jsou reprodukční návod pro vlastní oddělený checkout a testovací prostředí, nikoli záznam, že byly nyní spuštěny.

## Vrstvy důkazu

| Kontrola | Co doloží | Co sama nedoloží |
|---|---|---|
| Čtení implementace | Existující větev, registraci, konstantu, dotaz, callback | Úspěšný běh s reálnými závislostmi. |
| Izolovaná funkce se syntetickým vstupem | Konkrétní výsledek zadané větve; při nezávislém očekávání i numerickou shodu | Úplný HTTP/DB tok, aktualizaci widgetu nebo klinickou vhodnost. |
| HTTP test s falešným klientem či DB | Smlouvu a odpověď v simulovaných stavech | Skutečné síťové oprávnění, proxy, transakce či migraci. |
| PostgreSQL integrační test | Dotazy a transakce nad konkrétním schématem a driverem | Doručení alarmu telefonem ani obnovu celé instance. |
| Sestavení APK/PRG | Překlad a balení dané varianty | Správné chování na všech fyzických zařízeních. |
| Průchod na zařízení | Konkrétní scénář v doloženém OS/firmwaru/stavu oprávnění | Obecnou podporu všech telefonů nebo klinické schválení. |
| Odborné posouzení | Vymezené závěry odborníka pro danou populaci a účel | Automatickou správnost implementace jiné verze. |

Nulová hodnota, žádný výsledek a chyba jsou různé očekávané stavy. Test musí předem určit jednotku, čas, toleranci a způsob výběru dat. Například shoda IOB vzorce neověří, zda se do něj nedostala smazaná či nesynchronizovaná dávka.

## Backendová sada a testovací databáze

`backend/pytest.ini` sbírá `tests/test_*.py`, používá `asyncio_mode=auto`, pojmenované markery `db` a `rate_limit_on` a běžné pytest výpisy. Pin pytest-asyncio v současném souboru závislostí je 0.23.5; z konfigurace nelze vyvozovat pozdější volby životnosti event loopu, které zde nejsou nastavené.

**Session fixture vytváří a maže všechny tabulky testovací databáze a odpojuje ostatní spojení do ní.** Připravte jednorázovou instanci PostgreSQL a databázi `glucobite_test` bez skutečných dat. Guard v `conftest.py` dovolí pouze toto jméno DB a odmítne query/fragment URL ještě před importem aplikace. Kontrola jména však sama neurčuje, že server na daném hostu je bezpečný testovací server; ověřte celý cíl oddělené instance.

`conftest` nastaví `DATABASE_URL` podle testovací URL, vlastní testovací JWT, `ENVIRONMENT=test`, vypne SMTP přístup a vytvoří dočasné upload úložiště. Datové a credential šifrovací klíče používá přes `setdefault`; nevycházejte proto z produkčního prostředí, které už obsahuje jiné klíče. Izolovaná testovací data zahrnují i deník odvolání v rodiči uploadů. Po skončení se dočasný adresář uklízí.

Samostatný engine používá NullPool, aby spojení nepřecházela mezi event loopy testů. Běžná fixture `db` otevírá vnější transakci a vnořenou session a při úklidu vnější transakci vrací zpět. `committed_db` poskytuje session z testovacího sessionmakeru a při úklidu vrací pouze dosud nepotvrzenou transakci; již provedené commity tím nezmizí. Je určena scénářům, které potřebují skutečně potvrzená data, a nemá stejnou izolaci. HTTP klient nahrazuje dependency `get_db` a volá ASGI aplikaci přes HTTPS testovací adresu. Obyčejný test tohoto klienta není testem skutečného TLS nebo Nginxu.

Testy limiteru musí vyžádat marker `rate_limit_on`; jinak autouse fixture vrstvu vypne a pro každý test obnoví prázdnou procesovou paměť. Úspěšný autentizační test bez markeru tedy neověřuje odolnost proti opakovaným pokusům.

Po připravení izolované DB a prostředí lze z adresáře `backend` spustit:

```text
python -m pytest --timeout=300 --timeout-method=thread
```

Pinovaný plugin timeoutu podporuje tento projektový postup; hodnota není nastavena natvrdo v `pytest.ini`. Veřejné CI spouští z adresáře `backend` příkaz `python3 -m pytest -q -p no:cacheprovider` bez měření pokrytí. Nezaměňujte `-m "not db"` za záruku běhu bez databáze: session autouse fixture je součástí společného `conftest` a marker filtr sám její kód neodstraní. Pro čisté numerické kontroly dokumentace bylo použito samostatné izolované prostředí s výslovně náhradními závislostmi, ne tvrzení, že běžná sada přestala pracovat s DB.

## Dohled, mobil a nativní Android

Dohled má vlastní `requirements.lock` a sadu v `admin-dashboard/tests`. Projektový příkaz je z jeho adresáře `python -m pytest -rs`. Jeho konfigurace vypíná pytest cache. GitHub job po běhu kontroluje i text o přeskočených případech a považuje skip za chybu; historický celkový počet testů není pevnou součástí kontraktu.

Mobil používá `flutter analyze` a `flutter test`; veřejné CI před nimi spouští `flutter pub get --enforce-lockfile` s Flutterem 3.44.1 připnutým na commit a souběh testů nenastavuje. Obálka `mobile/build-apk.ps1` z vývojového prostředí autora (ve veřejném repozitáři není) omezuje testovací souběh na 2. Analyzer vynechává `third_party`, build a nativní/platformové adresáře. Zelený hlavní analyzer proto není automaticky kontrolou Kotlinu ani celého vendorizovaného forku.

Obálka `scripts/gb.ps1` patří k vývojovému prostředí autora a ve veřejném repozitáři není; její příkaz `test` vyhodnocuje strojové testDone a done události; `gb.ps1 mobil` test spustí jen po úspěšné analýze. Aktuální guard při 0 úspěšných a 0 neúspěšných vrací chybu 1 i při samých skipped. Chybějící/prázdný log nebo zásah stropu ticha má jinou větev NEVÍME s návratem 2. [Přesný výklad a logy](../reference/provoz/gb-flutter-testy.md) vysvětlují také hidden události, nečtený nativní exit kód, chybějící done a odlišení přejatých projektových výsledků. Tento statický přezkum žádnou sadu nově nespustil.

Nativní JVM testy relace pera jsou v Android projektu a používají JUnit 4.13.2. Gradle wrapper (`gradlew`, `gradlew.bat`) ve veřejném repozitáři není a veřejné CI tyto testy nespouští. V prostředí autora se spouštějí z `mobile/android` příkazem `./gradlew :app:testDebugUnitTest`; postup z čistého veřejného klonu dokumentace neověřila. Používají testovací pero; NFC přiložení a fyzická relace vyžadují samostatný průchod. Build a Gradle mohou vytvářet cache, stahovat závislosti a používat systémové nástroje; tyto kroky patří do připraveného vývojového prostředí.

## Co hlavní GitHub CI skutečně dělá

Workflow `.github/workflows/ci.yml` veřejného repozitáře [glucobite/glucobite](https://github.com/glucobite/glucobite) běží při push a pull request směrem na `main`. Obsahuje následující oddělené joby:

| Job | Současná kontrola |
|---|---|
| Tajemství a soubory, které sem nepatří | Zakázané názvy souborů (klíče, podpisové identity, datové exporty), veřejný tripwire obecných vzorů a gitleaks v obrazu připnutém digestem. Není očistou historie ani skenerem všech citlivých hodnot uvnitř povoleného textu. |
| DCO | Řádek Signed-off-by v každém commitu; běží jen u pull requestu. |
| Kontrola workflow | zizmor nad soubory workflow. |
| Backend lint | Ruff 0.3.2 nad `backend`. |
| Backend testy | Python 3.12, služba PostgreSQL 15 Alpine připnutá digestem, testovací DB `glucobite_test`, `requirements.txt` a `requirements-dev.txt`, `python3 -m pytest -q -p no:cacheprovider`. |
| Dohled testy | Python 3.12, vlastní `requirements.lock`, `pytest -rs`; každý přeskočený test je chyba. |
| Vzor serveru a pomocník `deploy/` | `pytest deploy/tests` a kontrola, že vzor `docker compose` jde načíst. |
| Mobil | Flutter 3.44.1 připnutý na tag i commit, `flutter pub get --enforce-lockfile` (zámek se nesmí změnit), `flutter analyze` a `flutter test`. |

Workflow neměří pokrytí testy a nic nenahrává do služby Codecov. Neobsahuje podpis ani balení APK a úplnou obnovu záloh; widget a ciferník mají vlastní CI v repozitáři [glucobite/glucobite-garmin](https://github.com/glucobite/glucobite-garmin).

## Záznam výsledku

Uveďte verzi zdroje, prostředí, příkaz, datum, souhrn passed/failed/skipped/xfail, důvod výjimek a cestu k úplnému výstupu. Zvlášť zapište, zda byl test pouze zkompilován, sesbírán, nebo skutečně vykonán. Při opravě testovacího nástroje oddělte jeho původní selhání od zjištění o aplikaci.

Pro číselné příklady dokumentace je navíc uložen vstup, očekávání, skutečný výstup, tolerance a otisk testovaného zdroje. Nepřenášejte počet těchto kontrol na celkovou kvalitu aplikace: jednotlivé sady ověřují vyjmenované větve, ne všechny procesy. Scénáře telefonu, hodinek, SMTP, nové instalace, obnovy a odborného posouzení mají samostatný stav.

[Čtení testové potvrzenky v dohledu](../technika/dohled-provozni-potvrzenky.md) má samostatnou důkazní úroveň. Vyžaduje čerstvý plný běh, explicitní zelený příznak a minimální počet prošlých testů, ale samo nepřepočítává soulad počtů neúspěchů ani neporovnává commit s nasazením. Selhání nočního obalu a červená dokončená sada jsou odlišné stavy.
