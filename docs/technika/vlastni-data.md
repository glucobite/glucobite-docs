# Vlastní data: serverový export, deaktivace a výmaz

Před odstraněním User se ve stejné SQL transakci [upraví uchované pozvánky domácnosti](overeni-emailu-a-vymaz-pozvanek.md#jak-souvisi-vymaz-uctu-s-pozvankami). Počty čtyř aktualizací se mohou překrývat a nepřidávají se do odpovědního deleted/total_rows. Pozvánky zůstávají v seznamu, jejich použitý kód se odstraněním vazby účtu neobnoví.

[Technická příručka](README.md) · [API](../api/vlastni-data.md) · [Mobilní průchod](moje-data-mobil.md) · [Datový slovník](data/README.md) · [Provozní dočištění](../provoz/vymaz-a-kos.md) · [Úplná reference](../reference/backend/vlastni-data.md)

`DataSubjectService` sdílí jeden explicitní registr `OWNED_TABLES` mezi exportem a výmazem. Router pracuje pouze s `current_user`; volající si nemůže zvolit jiný účet tělem nebo query. Pojem „všechna moje data“ zde znamená konkrétní rozsah tohoto registru, vybranou účtovou sekci a osobní upload složku. Není to bitová kopie celé instance, všech logů, záloh a odvozených výzkumných kopií.

Aktuální zdroje a doložená vydání odlišuje [matice platnosti](../zmeny/vydani.md). Oba celé moduly nyní zahrnují 49 aktuálních vlastních definic: 48 zachovaných identit a jeden nový stavový helper. Nový přezkum je zdrojový a neprovedl aplikaci, DB ani výmaz. Starší U15 má vlastní historický významový přezkum a 39 izolovaných kontrol exportních větví s původními otisky a náhradami; ty se nevydávají za nový běh. [Výmaz účtu a darování](vymaz-uctu-a-darovani.md) vysvětluje novou místní trojici údajů i samostatné odvolání.

## Rozsah a vlastnictví

Registr obsahuje **62 tabulek**, z nichž **56 exportuje** a **61 explicitně maže**. Šest tabulek se pouze maže: donation_identity, refresh_tokens, password_reset_tokens, device_tokens, garmin_pair_codes a oauth_states. Darovací identita obsahuje tajemství a do vlastního exportu touto cestou nepatří. Audit_logs se naopak exportuje, ale explicitně nemaže; jeho vazba `user_id` má při smazání účtu přejít na null. Záznam může dál obsahovat numerický identifikátor, účel, počty a další auditní kontext. Samotné vynulování jednoho FK není důkaz anonymizace celého auditu.

Přímé vlastnictví znamená `model.user_id == uid`. Meal_aliases používá poddotaz do vlastních meals; supply_operation_receipts poddotaz do vlastních user_supplies. Tyto děti se v registru nacházejí před rodiči pro mazání. Registry filtr nepřidává `is_deleted=false`, takže zahrnuje i zachované tombstony. Účet users není řádnou položkou registru: exportuje se výslovnou účtovou sekcí a maže zvlášť poslední.

Původní ověření vůči tehdejším deklaracím ORM modelů nenašlo tabulku se sloupcem user_id, která by v registru chyběla. Toto pravidlo samo nedokazuje pokrytí každé možné nepřímé či pseudonymní vazby. Potlačení tréninku a registr datových artefaktů mají vlastní životní cyklus.

### Přehled všech položek

Význam polí a vztahů je v odkazovaném datovém slovníku. Pořadí tabulky odpovídá pořadí explicitního mazání; „ne“ u exportu je úmyslná výjimka.

| Tabulka | Vlastnictví | Export | Výmaz |
|---|---|---|---|
| [meal_aliases](data/jidlo.md#db-meal-aliases) | via_meals | ano | ano |
| [isf_korekce](data/parametry.md#db-isf-korekce) | user_id | ano | ano |
| [insulin_doses](data/udalosti.md#db-insulin-doses) | user_id | ano | ano |
| [bolus_suggestions](data/jidlo.md#db-bolus-suggestions) | user_id | ano | ano |
| [meal_responses](data/jidlo.md#db-meal-responses) | user_id | ano | ano |
| [missed_bolus_events](data/jidlo.md#db-missed-bolus-events) | user_id | ano | ano |
| [meal_protocols](data/jidlo.md#db-meal-protocols) | user_id | ano | ano |
| [meal_events](data/jidlo.md#db-meal-events) | user_id | ano | ano |
| [meals](data/jidlo.md#db-meals) | user_id | ano | ano |
| [meal_categories](data/jidlo.md#db-meal-categories) | user_id | ano | ano |
| [glucose_readings](data/udalosti.md#db-glucose-readings) | user_id | ano | ano |
| [iob_timeline](data/parametry.md#db-iob-timeline) | user_id | ano | ano |
| [isf_estimates](data/parametry.md#db-isf-estimates) | user_id | ano | ano |
| [rescue_events](data/udalosti.md#db-rescue-events) | user_id | ano | ano |
| [user_rescue_items](data/pomucky.md#db-user-rescue-items) | user_id | ano | ano |
| [blood_pressure_readings](data/udalosti.md#db-blood-pressure-readings) | user_id | ano | ano |
| [hba1c_readings](data/udalosti.md#db-hba1c-readings) | user_id | ano | ano |
| [weight_readings](data/udalosti.md#db-weight-readings) | user_id | ano | ano |
| [medical_documents](data/dokumenty.md#db-medical-documents) | user_id | ano | ano |
| [lab_results](data/dokumenty.md#db-lab-results) | user_id | ano | ano |
| [insulin_pen_subtypes](data/parametry.md#db-insulin-pen-subtypes) | user_id | ano | ano |
| [user_iob_settings](data/parametry.md#db-user-iob-settings) | user_id | ano | ano |
| [iob_nabeh_odhady](data/parametry.md#db-iob-nabeh-odhady) | user_id | ano | ano |
| [user_pen_configs](data/pomucky.md#db-user-pen-configs) | user_id | ano | ano |
| [sensor_sessions](data/pomucky.md#db-sensor-sessions) | user_id | ano | ano |
| [Historie parametrů user_profile_history](historie-parametru-profilu.md) | user_id | ano | ano |
| [user_profiles](data/ucet.md#db-user-profiles) | user_id | ano | ano |
| [user_app_settings](data/ucet.md#db-user-app-settings) | user_id | ano | ano |
| [user_data_sources](data/integrace.md#db-user-data-sources) | user_id | ano | ano |
| [supply_operation_receipts](data/pomucky.md#db-supply-operation-receipts) | via_supplies | ano | ano |
| [user_supplies](data/pomucky.md#db-user-supplies) | user_id | ano | ano |
| [app_event_log](data/dohled.md#db-app-event-log) | user_id | ano | ano |
| [app_error_log](data/dohled.md#db-app-error-log) | user_id | ano | ano |
| [notification_log](data/udalosti.md#db-notification-log) | user_id | ano | ano |
| [model_a_shadow_predictions](data/souhlasy.md#db-model-a-shadow-predictions) | user_id | ano | ano |
| [report_snapshots](data/dokumenty.md#db-report-snapshots) | user_id | ano | ano |
| [report_tokens](data/dokumenty.md#db-report-tokens) | user_id | ano | ano |
| [user_consents](data/souhlasy.md#db-user-consents) | user_id | ano | ano |
| [dexcom_connections](data/integrace.md#db-dexcom-connections) | user_id | ano | ano |
| [garmin_connections](data/integrace.md#db-garmin-connections) | user_id | ano | ano |
| [libre_connections](data/integrace.md#db-libre-connections) | user_id | ano | ano |
| [garmin_daily_data](data/integrace.md#db-garmin-daily-data) | user_id | ano | ano |
| [garmin_realtime_readings](data/integrace.md#db-garmin-realtime-readings) | user_id | ano | ano |
| [garmin_ciq_samples](data/integrace.md#db-garmin-ciq-samples) | user_id | ano | ano |
| [garmin_ciq_agg_state](data/integrace.md#db-garmin-ciq-agg-state) | user_id | ano | ano |
| [device_monitor_heartbeats](data/dohled.md#db-device-monitor-heartbeats) | user_id | ano | ano |
| [garmin_activities](data/integrace.md#db-garmin-activities) | user_id | ano | ano |
| [health_connect_daily](data/integrace.md#db-health-connect-daily) | user_id | ano | ano |
| [health_connect_hr_readings](data/integrace.md#db-health-connect-hr-readings) | user_id | ano | ano |
| [oura_tokens](data/integrace.md#db-oura-tokens) | user_id | ano | ano |
| [oura_daily_sleep](data/integrace.md#db-oura-daily-sleep) | user_id | ano | ano |
| [oura_daily_readiness](data/integrace.md#db-oura-daily-readiness) | user_id | ano | ano |
| [oura_heartrate](data/integrace.md#db-oura-heartrate) | user_id | ano | ano |
| donation_packages | user_id | ano | ano |
| donation_settings | user_id | ano | ano |
| donation_identity | user_id | ne | ano |
| [refresh_tokens](data/ucet.md#db-refresh-tokens) | user_id | ne | ano |
| [password_reset_tokens](data/ucet.md#db-password-reset-tokens) | user_id | ne | ano |
| [device_tokens](data/ucet.md#db-device-tokens) | user_id | ne | ano |
| [garmin_pair_codes](data/ucet.md#db-garmin-pair-codes) | user_id | ne | ano |
| [oauth_states](data/ucet.md#db-oauth-states) | user_id | ne | ano |
| [audit_logs](data/dohled.md#db-audit-logs) | user_id | ano | ne |

## Účtová sekce a redakce

`account` obsahuje id, email, username, is_active, is_admin, created_at a updated_at. Neobsahuje hash hesla, email_verified ani created_via. Ostatní tabulky se serializují přes jejich deklarované sloupce, takže nová pole modelu mohou automaticky vstoupit do exportu, i když samotný registr tabulek zůstane stejný.

Nenull hodnota sloupce se nahradí `[redacted]`, pokud jeho název bez ohledu na velikost písmen obsahuje token, password, secret, oauth, hashed, credential, enc_user, enc_pass nebo enc_email. Null zůstává null. Jde o pravidlo názvu sloupce, nikoli rekurzivní kontrolu všech vnořených hodnot: například klíč `token` uvnitř obyčejného sloupce payload touto metodou odstraněn není. Na sanitaci při vzniku takových dat se musí nahlížet samostatně.

Ostatní hodnoty jdou přes `decrypt_json`. Platný šifrovaný obal se dešifruje, starý plaintext projde. Při chybě klíče však současný helper vrací původní obal; export proto nemá zaručenou čitelnost každého blobu jen tím, že skončí HTTP 200. Stejné omezení platí pro `decrypt_bytes` u příloh: nerozšifrovatelný obsah může být přiložen jako původní bajty. Podrobnosti má [reference šifrování](../reference/backend/bezpecnost-zaklad.md).

JSON fallback zapisuje datum/čas pomocí isoformat, Decimal převádí na float, binární skalární hodnotu na `[binary]`, Enum na jeho value a neznámý typ na str. Časová hodnota řádku se zde nepřevádí do uživatelova pásma; generated_at manifestu je UTC. Převod Decimal na float může ztratit desetinnou přesnost.

## Vytvoření ZIP a JSON

ZIP obsahuje `account.json`, `tables/<tabulka>.json`, dostupné `files/<relativní cesta>` a `manifest.json`. Tabulkové řádky se čtou přes `stream_scalars` s `yield_per=1000` a zapisují jeden po druhém; bez ORDER BY není pořadí řádků kontraktem. ZIP používá DEFLATE. Každá jednotlivá souborová příloha se naproti tomu načte celá a dešifruje v paměti před vložením. Omezení paměti tabulkového proudu není zárukou konstantní paměti každé přílohy.

JSON má account, tables a manifest; binární přílohy nepřikládá. Také se píše postupně do dočasného souboru. Manifest se v obou formátech sestavuje poslední, aby znal počty skutečně serializovaných řádků. JSON v manifestu uvádí metadata souborů podle jejich velikosti **na disku**, zatímco ZIP uvádí velikost vloženého, obvykle dešifrovaného obsahu. Oba údaje se proto mohou legitimně lišit. `summary.files` u JSON je počet nalezených referencí, nikoli počet přiložených binárek.

Oba formáty nyní sdílejí průchod přes `os.stat` a `os.walk(onerror=...)`. Neexistující kořen je známé prázdno; neověřitelný kořen, chyba výpisu nebo jiná OSError souboru se zaznamená. FileNotFoundError při souběžném zmizení souboru se přeskočí bez příznaku neúplnosti. Kořen vychází z int(uid), ale není zde úplná politika symbolických odkazů: stat může následovat souborový odkaz. Ověření neměnilo práva ani symlinky skutečného úložiště.

Služba nevolí zvláštní izolační úroveň, uzávěrku v čase ani zámek celého účtu. Pořadové čtení mnoha tabulek tak dokumentace nepovažuje za důkaz jediného konzistentního okamžiku všech dat při souběžných zápisech. Izolované nosičové kontroly neměří PostgreSQL souběh ani spotřebu paměti velké produkční historie.

### Manifest není identita vydání

Manifest nese schema_version=1, app_name, generated_at, user_id, format, seznam tabulek s počty, výjimky s důvody, total_rows, souborová metadata, files_complete, files_unverifiable a redakční vzory. `app_version` ale pochází z pevné konstanty **1.0.0** v této službě. Tento údaj nelze použít k určení skutečné současné verze backendu, provedených migrací nebo mobilní sestavy.

### Audit a dočasné soubory

Dočasné soubory vznikají s delete=false. Běžná Exception při sestavování vyvolá pokus o jejich smazání a chyba se znovu vyhodí. Teprve po sestavení služba zapíše data.export audit a commitne jej. Po úspěšném návratu router vytvoří FileResponse s BackgroundTask pro unlink. Starlette 0.47.2 po běžném dokončení FileResponse spouští background úkol, ale časné návraty 400/416 při vadném nebo nevyhovujícím Range a výjimky při přípravě či přenosu mohou tento bod minout. Volání není chráněno všeobecným finally; background cleanup tedy není zárukou úklidu při každém ukončení. Viz [oficiální FileResponse 0.47.2](https://github.com/encode/starlette/blob/0.47.2/starlette/responses.py#L339-L377) a [BackgroundTask](https://github.com/encode/starlette/blob/0.47.2/starlette/background.py#L17-L29).

**Audit/commit exportu leží mimo blok úklidu při sestavování.** Pokud tato pozdní fáze selže, hotový export může zůstat v temp, aniž vznikne FileResponse se svým cleanupem. Takový případ byl vykonán se syntetickým ZIPem. Také samotný background unlink má jen warning při OSError, bez trvalé fronty dalšího pokusu. Blok sestavení zachytává Exception, nikoli všechny BaseException. Provozní ochrana dočasného prostoru proto zůstává relevantní i při obvyklém úspěšném úklidu.

Exportní audit vzniká až po sestavení, takže nelze očekávat, že záznam právě probíhajícího exportu bude zároveň zahrnut v jeho vlastní tabulce audit_logs. Žádné z těchto čtení samo o sobě není nevratnou změnou zdravotní historie; vzniká však audit a dočasná citlivá kopie.

## Deaktivace

Služba provede UPDATE users.is_active=false pro vlastní ID, odvolá všechny jeho refresh relace, zapíše account.deactivated a commitne. Nemění přístupové údaje a přepínače jednotlivých integrací. Další přihlášení a sběr musí respektovat aktivitu účtu v navazujících vrstvách. Tato funkce neprovádí místní odhlášení telefonu ani nezavádí samoobslužné tlačítko reaktivace.

Audit old_value používá pevně true, nikoli nově načtenou původní hodnotu. Opakované přímé vyvolání služby proto není důkazem další změny z aktivního stavu; opakovaný HTTP přístup navíc může zastavit autentizace neaktivního účtu. Metoda nemá vlastní rollback catch; správu selhané session řeší její okolí.

## Výmaz: pořadí a transakční hranice

1. Služba zachytí uid/email/username a nejprve zjistí místní darovací stav. Potom spočte delete-enabled tabulky. Jde o předběžné počty, nikoli rowcount pozdějších příkazů; users do součtu nepatří. Kontrola darování sama neodesílá odvolání a běžná zachycená chyba vrací neznámé hodnoty.
2. Zapíše account.deleted audit s otisky emailu/jména a s numerickým uid, tabulkovými počty a kontextem. Audit se explicitně nemaže.
3. Vytvoří pseudonymní potlačení dalšího tréninkového použití a pokusí se odstranit datové artefakty obsahující tento subjekt. Tato návaznost může fyzicky smazat de-id soubor už před commitem; není součástí vratného přesunu osobních uploads.
4. Osobní upload složku zkusí přesunout do .trash. Jestli rename nebo ověření existence selže OSError, odloží mazání z původního místa až za commit. „Neověřitelné“ se nepovažuje za prázdné.
5. Explicitně maže položky registru v pořadí dětí před rodiči; users maže poslední. Commit potvrzuje tuto databázovou část.
6. BaseException v DELETE nebo commitu vyvolá nejprve pokus o návrat osobních souborů, potom rollback. Selhání rollbacku se loguje a původní výjimka má přednost. Konflikt s nově vzniklou původní složkou se nepřepisuje; zbytek zůstává v koši a hlásí ERROR.
7. Po commitu `_smaz_strom` odstraňuje osobní soubory po jednom a počítá skutečně potvrzená odstranění. Při nedokončeném úklidu mimo koš zkusí znovu přesun; jinak vytvoří .odlozeno značku, a pokud ani to nejde, hlásí unscheduled.
8. Samostatně uklidí místní darovací outbox a nakonec zapíše událost do deníku odvolání mimo databázi. Deník má vlastní best-effort kontrakt a vrací bool; hard_delete jeho návratovou hodnotu nevyhodnocuje jako důvod ke změně již provedeného výmazu. Tento krok nevolá přijímací HTTP DELETE.

Databázovou atomickou hranici nelze rozšířit na všechny soubory, fyzické artefakty, externí zálohy nebo místní telefon. Chyba před blokem po přesunu má jiné zacházení než chyba uvnitř něj. Testované nosiče potvrzují pořadí volání a návrat syntetických uploads; neprokazují transakční rollback skutečného PostgreSQL nebo obnovu už odstraněných výzkumných kopií.

Výsledek služby obsahuje deleted, files_deleted, files_cleanup_pending, files_cleanup_scheduled, training_suppressed, artifacts_purged, donation_files_deleted/pending a tři místní darovací indikátory. HTTP vrstva předává jen veřejnou část včetně nové trojice; darovací souborové počty dál vynechává. `files_cleanup_pending` může být jedna neověřená složka s neznámým počtem souborů; není vždy přesným čítačem. Podrobná pravidla má [provozní dočištění](../provoz/vymaz-a-kos.md).

## Důkaz a známé meze

Provedeno 87 kontrol původních schémat, služby a HTTP cest. Načteny původní ORM deklarace všech modelů pro kontrolu registru a SQL výrazů; DB/audit/token/suppression/ledger/password jsou výslovné nosiče. Původní Fernet helper pracoval pouze se syntetickým klíčem. Souborové přesuny, zápisy ZIP/JSON a mazání proběhly v nově vytvořeném hlídaném podstromu dokumentace. TestClient volal ASGI uvnitř procesu, bez vnějšího serveru. Windows asyncio potřeboval pouze interní loopback socketpair pro komunikaci vlastního event loopu.

Neproveden skutečný PostgreSQL, FK kaskády této úplné cesty, zátěž dlouhé historie, původní autentizace, skutečné heslo ani export či výmaz pacientských dat. Stávající projektové testy se skutečnou testovací DB zde nebyly spuštěny. Izolovaný úspěch neznamená klinické, právní nebo provozní převzetí celého systému.

[Podrobná větev tréninkových kopií a deníku](denik-odvolani.md) nyní pokrývá všech 24 symbolů služeb, pseudonymů a souvisejících CLI. Ověřený fyzický výmaz syntetické kopie může předcházet chybě auditu; nejde o vratný koš osobních uploads.

## Úplnost příloh a její meze

`files_complete` je přesně informace, zda seznam `files_unverifiable` zůstal prázdný. Každá neověřitelná položka obsahuje relativní `path` s prefixem files/ a jméno třídy chyby, například PermissionError. Jedna položka může zastupovat celý nepřístupný adresář s neznámým počtem souborů. Není to výčet všech chybějících bajtů.

ZIP zpracuje čitelné přílohy a nečitelné vynechá s tímto záznamem; JSON zapisuje jen jejich metadata. Stav true u JSON proto nepotvrzuje, že by šel otevřít nebo rozšifrovat jejich obsah. Ani ZIP příznak nenahrazuje kontrolu správnosti dešifrování či konzistence všech tabulek. Soubor zmizelý mezi jednotlivými kroky se může vynechat jako neexistující bez chyby.

Při neúplnosti manifest doplní varování do notes. Jeho začátek přesto stále říká „Kompletní export“; rozhodující je strukturovaný příznak a seznam chyb. Souhrnný log data.export_files_unverifiable obsahuje počet a první typ chyby. Nižší provozní diagnostika neověřitelného kořene může obsahovat absolutní cestu, přestože manifest ji neobsahuje.

Služba předává počet neověřitelných položek v summary a auditu data.export. Router summary zahodí a pošle soubor se standardním HTTP 200. Mobil kopii uloží a nabídne sdílení, ale manifest nevyhodnocuje. Částečný export tak může mít běžnou zprávu „Export hotový“ (FIND-D3-630). Uživatel musí stav ověřit v manifestu, provozovatel může dohledat provozní chybu; žádná z těchto vět sama neprokazuje skutečný výpadek produkčního úložiště.

Nových 39 kontrol z 20. října vykonalo původní průchod, callback chyb, oba formáty, manifest, souhrn i auditní metodu nad syntetickými soubory. Chyby stat/walk/getsize/open byly vložené do místních náhrad. DB, registr dvou smyšlených tabulek, proud řádků, audit a decryptor měly výslovné nosiče. Skutečné šifrovací klíče, účet, HTTP server ani telefon se nepoužily. Původních 87 kontrol se nezapočítává podruhé.

## Darovací soubory při výmazu účtu

Po úspěšném databázovém commitu a úklidu uploads se zkouší odstranit také vlastní darovací odchozí složka. Běžná chyba odvození cesty či mazání se mění na interní pending; nevrací již provedený výmaz databáze. Nové donation_files_deleted a donation_files_pending existují ve výsledku služby, ale router je do AccountDeleteResponse vůbec nekopíruje. Staré files_cleanup_pending popisuje úklid uploads a nelze je považovat za součet obou oblastí. Běžná odpověď DELETE proto sama nedokládá dokončení darovacího diskového úklidu. Výmaz účtu rovněž neodvolá všechny kopie již předané příjemci. Jde o statický průchod současné návaznosti, nikoli provedený výmaz. [Vlastní helper a jeho meze](../reference/backend/vlastni-data.md#symbol-4ddd12745d1a163f).
