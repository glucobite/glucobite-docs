# Jak poznat zdravý server

[Provoz](README.md) · [Systém v dohledu](../dohled/system.md) · [Start serveru](../technika/start-serveru.md)

Vlastník: provozní správce. Vydání: [snímek V1](../zmeny/vydani.md). Stav: význam polí a větve ověřeny v kódu; živý server nebyl kontaktován. Následující rozhraní se používají v oddělené ověřovací sestavě nebo při oprávněné provozní kontrole.

## Tři různé otázky

| Požadavek | Přístup | Výsledek a omezení |
|---|---|---|
| `GET /api/health/live` | Bez aplikačního klíče | `SELECT 1` v DB; HTTP 200 a `status=ok`, jinak 503 a `db_unavailable`. Nezkouší disk, migrace, přenosy ani telefon. |
| `GET /api/health` | Bez aplikačního klíče | DB a upload adresář; HTTP 200 i při `status=degraded`. Je nutné číst `checks.database.status` a `checks.storage.status`. |
| `GET /api/health/ops` | Hlavička `X-API-Key`, shoda s neprázdným `STATUS_API_KEY` | Migrace, registr úloh, úložiště a potvrzenka zálohy. Chybějící či nesprávný klíč → 401. Horní `status=ok` není souhrn všech dílčích kontrol. |

Pole `version` v těchto odpovědích pochází ze statické verze FastAPI aplikace `1.0.0`. Pro verzi backendu čtěte v ops `backend_version` a porovnejte ji s [evidencí vydání](../zmeny/vydani.md). Verzi databáze určuje `migrations`, nikoli tato textová verze.

Veřejná readiness odpověď neobsahuje provozní DSN ani text zachycené databázové výjimky. Logy mohou mít podrobnější údaje; nelze je bez kontroly automaticky zveřejnit. Zápisová kontrola disku vytvoří malý soubor, ověří jeho obsah a smaže jej. Výsledek běžně drží až 300 sekund v paměti, takže dva bezprostřední dotazy nemusejí znamenat dva nové pokusy. Při chybě spuštění sondy může zůstat předchozí výsledek.

## Migrace

`migrations.current` jsou revize z databáze, `migrations.head` hlavy dostupných skriptů. `ok=true` vyžaduje neprázdnou shodnou množinu. Chyba čtení vrací `ok=null`, `status=check_failed`; není to prokázaná shoda. Pokud množiny nesouhlasí, porovnejte nasazený obraz a revize, log startu a případnou chybu migrace. Nepoužívejte změnu samotného čísla revize jako náhradu provedení migrace.

## Plánované úlohy

Registr očekává 13 pojmenovaných smyček. `ever_ran` znamená existenci záznamu v paměti, nikoli úspěch pro každého pacienta. `tick_count` počítá zaznamenané průchody, `success_count` úspěšné cykly a `processed_count` hodnoty nahlášené jednotlivými úlohami. Jejich jednotka nemusí být mezi úlohami stejná. Restart čítače vynuluje.

Chybějící úloha se objeví v `missing_tasks`. `failing_tasks` obsahuje úlohy s alespoň jedním selháním od posledního zaznamenaného úspěchu. `last_error` je jen třída výjimky. `stale_tasks` používá poslední úspěch, případně poslední tick, pokud úspěch ještě nebyl. Stáří musí být **větší než** `max(2,5 × interval, interval + 120 s)`. Při neznámém nebo nekladném intervalu se tato podmínka nevyhodnotí jako stale.

Například pětiminutový interval má práh 750 sekund. Přesně na hranici ještě stale není. Čerstvé opakované ticky nepřepíší stáří starého úspěchu. Hodinové úlohy mají jiný práh než minutové; jednotný limit pro celý seznam by byl chybný.

`all_ok` je pravda jen bez chybějících, zastaralých a právě selhávajících položek. Dokládá instrumentaci tohoto procesu. Neukazuje, zda pacient telefonu povolil oznámení nebo zda byla konkrétní notifikace slyšet.

## Potvrzenka zálohy v ops

Backend čte `backup_status.json` z nadřazené složky uploadů. Chybějící soubor → `never_ran`, nečitelný formát → `check_failed`. Stáří do 36 hodin včetně a kladné `db_bytes` i `uploads_bytes` tvoří zelenou větev. `model_registry_bytes` se zobrazuje, ale není podmínkou této zelené větve.

Jde o posouzení metadat, nikoli otevření archivu, kontrolu klíčů nebo obnovu databáze. Tato implementace navíc neodmítá čas potvrzenky v budoucnosti; záporné stáří může projít. Zkontrolujte proto také hodiny serveru a čas vytvoření potvrzenky. Dohled má vlastní kontrolu potvrzenek s odlišnými pravidly; její zelený odznak nelze zaměnit za tento algoritmus ani za úspěšnou obnovu.

## Praktické čtení výsledku

Nejprve ověřte dosažitelnost a TLS, potom liveness, potom obsah readiness a ops. Při chybě DB řešte spojení a log startu. Při chybě disku porovnejte připojený svazek, volné místo a skutečné UID/GID kontejneru; naslepo převzatý číselný `chown` není dokladem správných oprávnění. Při úloze bez ticku zkoumejte její start, při opakovaném selhání její poslední chybu a připojení zdroje. Nakonec ověřte konkrétní uživatelský průchod, kterého se zásah týkal.

Zdrojové kotvy: `backend/main.py::{liveness,readiness,ops_status}`, `utils/storage_health.py`, `tasks/task_registry.py`. Význam obrazovky se propojuje s [příručkou dohledu](../dohled/system.md).

U [serverového sběru integrací](../technika/sber-planovane-ulohy.md) se success zaznamená i při přeskočení obsazeného zámku. Dexcom a Libre počítají vybrané účty; Wearables dokončené uživatelské obálky. Zachycené chyby zdroje nebo nulový přísun proto mohou doprovázet kladný processed_count. Porovnávejte jej s časem měření a se samostatnými pozorovateli přísunu.

[Recalc, risk a outcome](../technika/prepocty-monitory.md) mají různý význam chyby: Recalc po pokusu všech účtů vyvolá souhrnnou chybu, zatímco risk a outcome mohou chyby jednotlivých účtů logovat a vrátit normální čítač. Úspěšný risk tick navíc není odesláním pacientského upozornění.

[Notification a bolus outcome](../technika/zpetne-vysledky.md) mají půlhodinové čekání po práci a mohou vrátit success 0 i po zachycených chybách všech účtů. Procesní record_outcome navíc probíhá před databázovým commitem, proto může krátkodobě či po selhání existovat čítač bez odpovídajícího uloženého výsledku.

[Plná testovací brána a její noční obal](plna-brana.md) vysvětlují původ potvrzenky a deníku. Nulový počet selhání obalu neznamená zelené testy; červená sada ho také nuluje. Při chybě logu je navíc nutné ověřit, zda se dítě vůbec spustilo.
