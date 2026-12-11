# Provozní logy a stav sběru chyb

[Provozní příručka](README.md) · [Dohled: Chyby appky](../dohled/chyby.md) · [Technický průchod](../technika/telemetrie-server.md) · [Konfigurace backendu](../instalace/konfigurace-backendu.md)

Tento postup rozlišuje původní procesní log, souborovou historii a agregovanou telemetrii v databázi. Každá vrstva může fungovat nebo selhat samostatně. Vlastník: provoz serveru. Dostupnost na konkrétním serveru určuje [evidence vydání](../zmeny/vydani.md).

## Postup při chybě nebo prázdném přehledu

1. Otevřete v dohledu **Chyby appky** a zkontrolujte stav serverového sběru. Zaznamenejte čas pohledu a to, zda jde o nově spuštěný proces.
2. Porovnejte last_flush_at, last_flush_error, pending a stav alive/degraded/stalled. Last_flush je pokus, může být prázdný nebo neúspěšný; nejde vždy o poslední úspěšné uložení.
3. Rozlišujte captured (výskyty přijaté do logiky sběru), pending (různé klíče v bufferu), written (vložené/aktualizované řádky) a DB events (součet occurrence_count v časovém okně). Neodečítejte je jako veličiny se stejnou jednotkou.
4. Při last_flush_error hledejte v oprávněném provozním logu server_error_telemetry.flush_failed nebo consent_lookup_failed. První znamená problém zápisu celé dávky; druhá problém připojení vlastníka, zatímco samotná chyba se může uložit bez něj.
5. Prověřte dostupnost původního logu i souborové historie. Událost logging.file_handler_failed oznamuje selhání zřízení souborového výstupu; stdout může fungovat dál. logging.file_handler.ok dokládá vytvoření handleru v daném startu, nikoli trvalou budoucí zapisovatelnost.
6. Při předávání podkladů vyberte relevantní čas a prohlédněte obsah. Původní stdout/souborový log neprochází stejnou redakcí jako DB telemetrie a nesmí se automaticky považovat za bezpečný veřejný export.

Nula dropped nevylučuje ztrátu při chybě DB: vybraná dávka se nevrací a tento čítač se nezvýší. Úspěšná smyčka scheduleru s processed 0 zase nemusí znamenat úspěšný zápis. Starší chyba last_flush_error může zůstat i po dalších prázdných průchodech; stav se odstraní až úspěšným neprázdným zápisem nebo novým procesem/resetem. Návod nepředpokládá vyvolání zkušební produkční chyby jako běžný první krok.

<a id="co-znamena-omezeny-popis-integrityerror"></a>
## Co znamená omezený popis IntegrityError

U události unhandled_exception může být místo původního textu databázové chyby uveden typ a název omezení, například syntetické IntegrityError (constraint=uq_example_unique). Pole exception pak obsahuje poslední formátované rámce a značku `<hidden — R2-8>`. Neznamená to, že chybu někdo opravil nebo že databázová operace uspěla. Klientovi tento handler vrací obecnou 500 a žádný vlastní SQL text nebo traceback.

Zvláštní pravidlo se týká SQLAlchemy IntegrityError. Jiné typy výjimek dál mohou předat původní text a úplný traceback. Skrytí SQL parametrů nastavené na enginu není odstranění celého driverového textu nebo všech logů. Název získaný přímo z atributu je pouze zkrácený; samotný původ z tohoto pole není potvrzením bezpečnosti jeho obsahu.

Při hledání příčiny rozlišujte event, typ chyby, cestu a čas od volného textu. Původní stdout/soubor, serverová telemetrie a zpráva vrácená klientovi mohou mít různý obsah. Předané podklady proto posuzujte podle skutečného kanálu; značka hidden v jednom eventu není osvědčením celého logového souboru. [Přesná pole a hranice](../technika/diagnostika-neosetrenych-chyb.md).

## Proč chybí běžné HTTP výpisy

Při startu se konkrétní loggery `httpx` a `httpcore` nastavují na `WARNING`, také v debug režimu. Stejné nastavení se zkusí při importu odesílacího modulu darování. Chybějící INFO/DEBUG výpis požadavku sám neznamená, že požadavek neproběhl nebo že vznikl výpadek. Vyhodnocujte výsledek podle příslušné funkce a jejího stavu.

Tato úprava neodstraňuje URL z textu zpráv a nezaručuje ochranu všech loggerů, jejich potomků nebo handlerů. Varování a chyby mohou být dál přítomné a před sdílením je stále potřeba prohlédnout obsah logu. Chyba nastavení konkrétního loggeru se tiše přeskočí; samotná přítomnost kódu proto není dokladem, že byl práh v určitém procesu úspěšně změněn. [Technický význam](../technika/telemetrie-server.md) a [karta helperu](../reference/backend/logovani-a-redakce.md#symbol-24d297e68e961263).

## Kde je soubor a co znamená rotace

Výchozí soubor je `/app/logs/glucobite.log`. Deklarace docker/docker-compose.yml mapuje `../logs:/app/logs`. Tato deklarace vysvětluje zamýšlené zachování souborů mimo kontejner; není důkazem konkrétního nasazení, práv, zálohy ani úspěšného připojení mountu.

Rotace používá default 50MiB a5záloh, tedy aktivní soubor plus pět záložních. Jde o přibližnou kapacitu kolem 300MiB, nikoli pevný diskový strop nebo garantovanou dobu historie; velikost jednotlivého logového záznamu a rychlost růstu mají vliv. Nové nastavení se uplatní při vytvoření handleru. Pouhé kopírování DB diagnostiky nezálohuje tyto logové soubory.

## Konfigurace čtená přímo logovací vrstvou

Tyto proměnné se čtou přímo z procesního prostředí, mimo hlavní Settings v config.py. Uvedené příklady jsou netajné a neobsahují hodnoty skutečného prostředí.

| Proměnná | Default / rozsah | Účinek a okamžik čtení |
|---|---|---|
| SERVER_ERROR_TELEMETRY_ENABLED | true | Brána loggerového procesoru a vykázaného state; vyhodnocuje se při volání. Přímý explicitní sběr/flush neblokuje. |
| SERVER_ERROR_TELEMETRY_CAPTURE_WARNINGS | true | Povolí warning s přítomným chybovým klíčem; při volání procesoru. |
| SERVER_ERROR_TELEMETRY_FLUSH_SECONDS | 60;5–3600 | Prodleva po flush; načtena při importu. |
| SERVER_ERROR_TELEMETRY_MAX_KEYS | 500;10–10000 | Default maximálního počtu různých klíčů bufferu v jednom procesu; při importu. |
| SERVER_ERROR_TELEMETRY_BUCKET_MINUTES | 5;1–60 | Zaokrouhlení minuty času flush v rámci hodiny; při importu. |
| SERVER_ERROR_TELEMETRY_CONSENT_TTL_SECONDS | 300;0–3600 | TTL kladné/záporné cache vlastníka v sekundách; při importu. Nula způsobí okamžitou expiraci při dalším čtení. |
| LOG_TO_FILE | true | Souborový handler vypnou přesné normalizované 0/false/no/off; při setup_logging. |
| LOG_DIR | /app/logs | Adresář pro glucobite.log; při připojení handleru. |
| LOG_FILE_MAX_BYTES | 52428800;minimum 1 | Velikost pro rotaci; při připojení handleru. |
| LOG_FILE_BACKUP_COUNT | 5;minimum 1 | Počet záložních souborů; při připojení handleru. |

Telemetrické boolean proměnné považují za kladné pouze 1/true/yes/on; neznámý přítomný text je false. LOG_TO_FILE má opačný způsob rozhodnutí: vše kromě čtyř záporných textů soubor povolí. Není správné tyto dva formáty zaměňovat. Neparsovatelné číselné hodnoty spadají na default; telemetrie má obě meze, rotace jen dolní.

## Jak interpretovat četnost

Při dvou handlerech může být jedna stdlib chyba započtena dvakrát, zatímco structlog událost jednou. Tento stav byl ověřen původním setup_logging se skutečnými formátovači a paměťovým souborovým výstupem. Změna poměru chyb knihoven a vlastního kódu nebo změna handlerů proto může ovlivnit četnost bez stejné změny počtu reálných poruch.

Noise_filtered ukazuje samostatné potlačení známých zpráv. Pravidla se načítají jednou; noise_rules_loaded a noise_rules_error odliší prázdný filtr od chybějících zásahů. Sdílený JSON používá i health-check, ale jeho řádkové hledání prefixu se liší od přesné backendové shody loggeru a prefixu.

Odvolání analytics_diagnostics neodstraňuje provozní serverovou událost, ale odpojí jejího vlastníka podle [úklidu diagnostiky](../technika/diagnostika-vymaz.md). Přehled uživatelských mobilních chyb serverové zdroje vylučuje i při přiřazeném user_id. Nezaměňujte nulu přiřazených řádků s nulou chyb.

[Provozní kontrola zdraví](kontrola-zdravi.md) doplňuje přesný rozsah řádkového filtru, omezení posledními 2000/4000 řádky a zacházení s chybějícím podkladem.
