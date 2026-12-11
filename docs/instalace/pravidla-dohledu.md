# Pevná pravidla dohledového centra

[Instalace](README.md) · [Nastavení procesu](konfigurace-dohledu.md) · [Výklad pravidel](../technika/dohled-pravidla.md) · [Hlídač](../provoz/hlidac-dohledu.md) · [Provozní doklady](../technika/dohled-provozni-potvrzenky.md)

Vlastník: vývoj a provoz dohledu. Platnost podle [dokumentovaného vydání](../zmeny/vydani.md). Katalog vychází z datovaného přezkumu zdrojových konstant a map; úzká aktualizace 5. 11. 2026 je vymezena níže. Pevné source hodnoty nejsou env proměnné a stejně pojmenovaný env klíč je nepřepíše. Nastavení DashboardSettings má [samostatný úplný katalog](konfigurace-dohledu.md).

Číselný práh sám neurčuje chování. Rozhodující je i porovnávací operátor, dostupný počet dat, pořadí bran a paměť hlídače. Tyto větve jsou popsány v navázaných příručkách. Nová verze konstant se načte s modulem v procesu; otevřený prohlížeč potřebuje nově předaná pravidla. Zde nebyla měněna žádná hodnota aplikace.

<a id="policy-globaly-20261105"></a>
## Vymezení aktuální změny pěti globálních hodnot

**Datovaná změna globálních hodnot 5. 11. 2026:** Tato aktualizace pokrývá pouze pět níže uvedených zdrojových definic. Devatenáct starších těl má přesnou byteovou shodu s přijatým podkladem, ale jejich globální vstupy se mohly změnit. Dvě dříve přijaté eventové role se neobnovují. Staré vykonané kontroly ani celý katalog nebyly nově spuštěny nebo znovu přezkoumány.

U stavu not_expected je třetí textová položka delší (152 → 167 kódových bodů Unicode bez escape sekvencí); přesné znění zůstává chráněné a není domýšlené. První dvě položky mají shodné obsahové otisky. Změněné komentáře kolem NAS pravidla nejsou novým provozním důkazem. Pět ručních příkladů tohoto přezkumu je `NOT_EXECUTED`; nic se nenasazovalo a žádná data se neotvírala.

## Katalog

U map je ve sloupci hodnota uvedena sada klíčů. Jejich účelem je pojmenování a prezentace, nikoli další nezávislé měření. Cesty logů jsou záměrně popsány podle role: provozovatel musí použít vlastní skutečné cesty a mounty, ne soukromou konfiguraci jiné instance.

| Klíč | Typ nebo jednotka | Hodnota či klíče | Význam a spotřebitel |
|---|---|---|---|
| `CRITICAL_STATES` | stavová množina | error, down, failed, conflict, rolled_back, critical, misconfigured | Aktuálně sedm zdrojových značek. browser_policy je předává prohlížeči jako criticalStates; nejde o klinický nebo úplný upozorňovací verdikt. |
| `WARNING_STATES` | stavová množina | ["degraded", "not_instrumented", "stale", "unknown"] | Varovné odznaky stale/degraded/unknown/not_instrumented. Neznalost je viditelná a není synonymem potvrzené poruchy. Společné čtení stavů a šablony. |
| `PAIRED_WINDOW_CRITICAL_MAX` | počet párů | 0 | Horní mez nulového párování při existujících pokusech. Samotná nula bez kontextu způsobilých pokusů není tento poplach. Hlídač párování a browser_policy. |
| `SHADOW_STALL_CYCLES` | počet cyklů | 2 | Počet navazujících kontrol stagnace; délka v minutách závisí na skutečném intervalu a dokončení cyklů. Stavový hlídač a browser_policy. |
| `SHADOW_PAIRED_RATIO_MIN` | poměr 0–1 | 0.35 | Dolní mez párování pro vznik poruchy při dostatečném jmenovateli. Stavový detektor shadow. |
| `SHADOW_PAIRED_RATIO_CLEAR` | poměr 0–1 | 0.55 | Horní mez pro uvolnění poruchy; mezilehlé pásmo uchovává předchozí stav. Stavový detektor shadow. |
| `SHADOW_MIN_ELIGIBLE` | počet pokusů | 30 | Nejmenší počet způsobilých pokusů pro interpretaci podílu. Nejde o počet pacientů. Stavový detektor shadow. |
| `AUTO_REFRESH_MS` | milisekundy | 60000 | Interval nabídnutý prohlížeči pro obnovu. Nevytváří sám časovač a není intervalem backendového sběru. browser_policy a JavaScript. |
| `HEALTHY_STATES` | stavová množina | ["active", "clear", "ok", "running"] | Přesně tyto texty helper is_unhealthy přijme jako zdravé; nepřítomný údaj má zvláštní větev. is_unhealthy a infrastrukturní posouzení. |
| `POSITIVE_HEALTH_COMPONENTS` | množina komponent | ["database", "migrations", "scheduler", "storage"] | Databáze, migrace, scheduler a storage vyžadují pozitivní podklad zdraví. Infrastrukturní hlídač. |
| `INGEST_EXPECTED_WITHIN_DAYS` | dny | 30.0 | Okno pro odvození očekávaných zdrojů v hlídači. Nejde o práh stáří každé metriky. Hlídač očekávaných zdrojů. |
| `INGEST_EXPECTED_WITHIN_SECONDS` | sekundy | 2592000.0 | Odvozený převod předchozích dní násobením 86400; stejná politika v jednotkách časové sondy. Hlídač očekávaných zdrojů. |
| `INGEST_FLOW_ALERT_STATES` | stavová množina | ["stale", "unknown"] | Pouze stale a unknown vytvářejí kandidáta toku; samotné degraded touto větví ne. classify_ingest. |
| `INGEST_NOT_CONFIGURED` | stavový klíč | "not_configured" | Známý nepoužívaný zdroj; není automaticky poruchou. classify_ingest a zobrazení. |
| `INGEST_SOURCES_IN_MESSAGE` | počet názvů | 3 | Omezení zdrojů vypsaných ve zprávě; neodstraňuje ostatní datové řádky. Hlídač a sestavení textu. |
| `INGEST_SOURCE_LABELS` | mapa šesti názvů | dexcom, libre, syai, garmin, oura, health_connect | Přibyl klíč syai; pevný text jeho popisku zůstává v tomto přezkumu neprůhledný. Překlad neprokazuje připojení nebo čerstvost. |
| `CGM_INGEST_SOURCES` | množina zdrojových klíčů | dexcom, libre, syai | Do množiny nově patří také `syai`, který posuzuje existující `classify_ingest`. Klíče nedokládají tři fyzická zařízení ani jejich účetní vazby. |
| `INGEST_FRESHNESS_EXEMPT` | mapa výjimek | health_connect (výjimka je přítomná) | Účinná výjimka Health Connect z této platformní čerstvostní větve. Historický text o čekání na APK není dnešní důkaz vydání telefonu. classify_ingest; zdrojovou změnu výjimky nelze nahradit novým APK. |
| `BACKUP_STALE_AFTER_HOURS` | hodiny | 36.0 | Stáří hlavní aplikační potvrzenky; strict větší hodnota je stale/error. backup_status.snapshot/read_status. |
| `NAS_COPY_STALE_AFTER_HOURS` | hodiny | 52.0 | Stáří druhé kopie; choose_nas_copy prosté stale přeznačí na unknown. NAS čteč a hlídač. |
| `NAS_COPY_LOG_PATH` | cesta v serveru | Cesta k příslušnému logu ve vlastní instalaci; zdroj obsahuje konkrétní serverovou cestu. | Cesta k provoznímu logu kopie pro vysvětlení; čteč obsah logu neotevírá. NAS texty a hlídač. |
| `BACKUP_LOG_PATH` | cesta v serveru | Cesta k příslušnému logu ve vlastní instalaci; zdroj obsahuje konkrétní serverovou cestu. | Cesta k logu aplikační zálohy pro vysvětlení; není cestou potvrzenky nebo archivu. Obecný zálohový text. |
| `SERVER_BACKUP_LOG_PATH` | cesta v serveru | Cesta k příslušnému logu ve vlastní instalaci; zdroj obsahuje konkrétní serverovou cestu. | Cesta k logu zálohy celého serveru v textu diagnostiky. Serverový zálohový text. |
| `SERVER_BACKUP_STALE_AFTER_HOURS` | hodiny | 52.0 | Stáří potvrzenky celého serveru, bez NAS přeznačení na unknown. backup_status.snapshot. |
| `BACKUP_FAIL_PHONE_AFTER_CONSECUTIVE` | počet selhání | 2 | Mez opakovaných selhání záloh pro eskalaci do telefonu. Je odlišná od okamžitého zobrazení failing. AlertWatcher a zálohové větve. |
| `BACKUP_FAIL_PHONE_AFTER_HOURS` | hodiny | 52.0 | Alternativní časová mez eskalace po posledním dobrém dokladu. AlertWatcher a zálohové větve. |
| `CERT_STATUS_STALE_AFTER_HOURS` | hodiny | 48.0 | Stáří potvrzenky TLS kontroly; není zbývající platností certifikátu. read_cert_status. |
| `CERT_EXPIRY_WARN_DAYS` | dny | 21 | Varování při známé nebo extrapolované rezervě přísně pod tuto mez. read_cert_status a jeho data pro šablonu. |
| `CERT_EXPECTED_ISSUER_CONTAINS` | text vydavatele | "Let's Encrypt" | Substring porovnávaný case-insensitive. Je politikou této sestavy, nikoli seznamem všech bezpečných certifikačních autorit. read_cert_status. |
| `CLEANUP_STALE_AFTER_HOURS` | hodiny | 180.0 | Týdenní kadence úklidu; starý doklad zůstáváerror. read_cleanup_status. |
| `CLEANUP_LOG_PATH` | cesta v serveru | Cesta k příslušnému logu ve vlastní instalaci; zdroj obsahuje konkrétní serverovou cestu. | Cesta k logu úklidu v diagnostickém textu. Samotná konstanta nic nečte ani nemaže. Úklidové texty. |
| `TEST_GATE_STALE_AFTER_HOURS` | hodiny | 26.0 | Stáří dokladu celé backendové sady. Starý zelený i červený výsledek je unknown, pokud jej nepřebije deník. read_test_gate_status. |
| `TEST_GATE_MIN_PASSED` | počet testů | 100 | Minimální známý počet passed pro zelený plný běh; nevyjadřuje úplnost testového pokrytí. read_test_gate_status a jeho text. |
| `TEST_GATE_LOG_PATH` | cesta v serveru | Cesta k příslušnému logu ve vlastní instalaci; zdroj obsahuje konkrétní serverovou cestu. | Cesta k logu testové brány pro diagnostické věty. test_gate_status._labelled. |
| `ERROR_BASELINE_CYCLES` | počet cyklů | 1 | Úvodní učící kontrola pro porovnávání technických chyb. Není filtrem uložených řádků. Detektor nových a rostoucích chyb. |
| `ERROR_NEW_MIN_EVENTS` | počet výskytů | 1 | Nejmenší četnost pro oznámení nového typu po vytvoření baseline. Detektor chyb. |
| `ERROR_SPIKE_MIN_DELTA` | počet výskytů | 25 | Minimální přírůstek pro nárůst chyby, vedle poměrové podmínky. Detektor chyb. |
| `ERROR_SPIKE_FACTOR` | násobek četnosti | 3.0 | Poměrová podmínka nárůstu, nevypovídá o pravděpodobnosti chyby na uživatele. Detektor chyb. |
| `ERROR_KEY_COOLDOWN_HOURS` | hodiny | 6.0 | Časové omezení opakování pro stejný klíč chyby. Stav detektoru chyb. |
| `ERROR_NOTICE_COOLDOWN_MINUTES` | minuty | 30.0 | Nejmenší odstup mezi diagnostickými zprávami této větve. Stav detektoru chyb. |
| `ERROR_NAMES_IN_MESSAGE` | počet názvů | 3 | Omezení vypsaných druhů chyb ve zprávě, ne velikosti DB agregátu. Sestavení textu chyb. |
| `PATIENT_ALERT_PREFIX` | prefix klíče | "patient:" | Jmenný prostor pacientských upozornění pro rozpoznání a deduplikaci. Hodnota sama není identifikátorem konkrétní osoby. AlertWatcher pacientské větve. |
| `PATIENT_REASONS_IN_MESSAGE` | počet důvodů | 3 | Omezení důvodů vypsaných v pacientské zprávě. Sestavení pacientského textu. |
| `PATIENT_PAGING_STATES` | stavová množina | ["critical"] | Pouze critical je v této konfiguraci stav pro pacientskou eskalaci správci. Nejde o doručení zdravotního alarmu pacientovi. AlertWatcher pacientské větve. |
| `PATIENT_REASON_LABELS` | mapa důvodů | never_reported, cgm_never_arrived, cgm_gap_now, cgm_gap_night_now, cgm_gap_short, cgm_gap_last_night, heartbeat_never, heartbeat_late, heartbeat_stale, monitoring_disabled, monitoring_unknown, dnd_unknown, hc_permissions_missing, hc_permissions_unknown, notifications_denied, low_alarm_off, backend_token_fault, exact_alarms_denied, battery_optimized, dnd_may_silence, fgs_not_running, watchdog_fired_recently, watchdog_not_armed | České vysvětlení kódů dodaných pacientským dohledem. Pojmy nikdy nebo alarmy nezvoní čteč znovu nezjišťuje; zdrojová služba a její meze mají přednost. Pacientské texty a stránka. |
| `GARMIN_METRIC_UNKNOWN` | stavový klíč | "unknown_metric" | Neznámý čas metriky v rozsahu sondy; není automaticky prokázaná absence celé historie. Garmin souhrn. |
| `GARMIN_METRIC_LABELS` | mapa 11 metrik | heart_rate, stress, body_battery, steps, calories, distance, floors, active_minutes, respiration, resting_heart_rate, spo2 | Česká zobrazovaná jména přijatých metrických klíčů. Neprovádí převod hodnot nebo časů. garmin_metric_summary. |
| `GARMIN_METRIC_STATE_LABELS` | mapa stavů na ikonu/název/výklad | ok, degraded, stale, unknown_metric | Prezentace ok,degraded,stale,unknown_metric. Původní text nikdyneposlal má mez FIND510; přesný význam je nedohledaná metrika sondou. garmin_metric_summary. |
| `GARMIN_REJECT_UNKNOWN` | stavový klíč | "unknown" | Neznámá instrumentace odmítnutí po startu nebo při chybějícím poli. garmin_reject_summary. |
| `GARMIN_REJECT_STATE_LABELS` | mapa stavů na ikonu/název/výklad | ok, rejecting, unknown | Zobrazení procesního čítače ok/rejecting/unknown, nikoli čerstvosti dat nebo klinického stavu. garmin_reject_summary. |
| `GARMIN_REJECT_REASON_LABELS` | mapa 12 důvodů | unknown_metric, malformed, stale_sample, future_sample, out_of_range, activity_malformed, activity_stale, activity_future, activity_bad_duration, activity_distance_dropped, activity_dup_in_batch, activity_write_failed | Jména odmítnutí metrik a aktivit včetně informativní deduplikace a ztráty samotné vzdálenosti. Ne každý důvod znamená ztrátu celé aktivity. garmin_reject_summary. |
| `PATIENT_SOURCE_LABELS` | mapa šesti zdrojů | oura, garmin, dexcom, libre, syai, health_connect | Přibyl syai. Pevné lidské popisky se nereprodukují; patient_source_text a předání mapy šabloně samy nezjišťují stav pacienta. |
| `PATIENT_SOURCE_STATE_LABELS` | mapa pěti stavů | ok, stale, no_data, unknown, not_expected | U not_expected zůstává trojice řetězců; první dvě položky jsou shodné, pouze třetí chráněný text má nový hash. Nejde o novou detekci očekávanosti. |
| `PATIENT_SOURCE_ANCHOR_LABELS` | mapa tří časových kotev | data, date, inserted | Odlišuje čas měření, den dat a náhradní čas vložení. Pacientský dohled a šablony. |
| `CONSENT_COLLECTION_COMPONENT` | klíč komponenty | "consent_collection" | Jmenné označení provozní kontroly sběru vůči souhlasům. Hlídač souhlasů a pravidla připomínek. |
| `BEZ_PRIPOMINKY` | množina komponent | ["consent_collection"] | Komponenty bez periodického připomínání, zde souhlasový sběr. První změna a zotavení mají samostatná pravidla. bez_pripominky a AlertWatcher. |
| `WATCHER_AUTH_COMPONENT` | klíč komponenty | "watcher_auth" | Vlastní problém oprávnění hlídače, oddělený od zdravotních dat. Hlídač autentizace. |
| `WATCHER_AUTH_CYCLES` | počet cyklů | 2 | Počet po sobě jdoucích chyb oprávnění před oznámením této větve. Hlídač autentizace. |
| `APK_OUTDATED_PREFIX` | prefix klíče | "apk_outdated:" | Rozpoznání upozornění na starou aplikaci; tato rodina má zvláštní vyloučení časových připomínek. bez_pripominky a kontrola verzí. |
| `OUTCOME_MEASURED` | stavový klíč | "measured" | Výsledek označeného vyhodnocování s alespoň nějakým součtem. Neznamená klinicky ověřeno. outcome_summary. |
| `OUTCOME_UNKNOWN` | stavový klíč | "unknown" | Dosud neznámý výsledek vyhodnocování nebo nedostupná instrumentace. outcome_summary. |
| `OUTCOME_NOT_MEASURED` | stavový klíč | "not_measured" | Výslovně neměřený typ úlohy. Není to naměřená nula úspěšnosti. outcome_summary. |
| `OUTCOME_STATE_LABELS` | mapa tří stavů | measured, unknown, not_measured | Ikona,název a výklad vyhodnocování upozornění. Časový údaj v textu není plánovačem této knihovny. outcome_summary a šablony. |
| `OUTCOME_TASK_LABELS` | mapa názvu úlohy | notification_outcome_monitor | České pojmenování notification_outcome_monitor; nemění množinu měřených úloh v backendu. outcome_summary. |

## Co nelze odvodit jen z popisku

Text o odeslání poplachu není doklad doručení. Mapa pacientských důvodů neověřuje znovu stav telefonu a samotná metrická poznámka unknown neprokazuje nepřítomnost celé historie. Současný Garmin lookup může některá stará osiřelá zařízení vynechat; přesnou mez popisuje [kapitola metrik](../technika/garmin-dohledove-metriky.md).

Health Connect výjimka zůstává účinná, i když její historické zdůvodnění zmiňuje čekání na tehdejší sestavení APK. Dostupnost dnešního APK se řídí maticí vydání; sama nezmění slovník policy. Odstranění této výjimky by byla změna aplikace mimo dokumentační zakázku.

Přísná hranice, hysteréze a opakování patří skutečnému spotřebiteli. Například platformní Garmin metriky mají jinou klasifikaci než procento čerstvých účtů, zelený testový doklad nepřepočítává všechny součty a čerstvý text zálohy sám nevynucuje plné ověření archivu. [Pravidla potvrzenek](../technika/dohled-provozni-potvrzenky.md) vysvětlují tyto rozdíly.

## Ověření

Úplnost katalogu byla porovnána se všemi vrcholovými přiřazeními policy.py a s otiskem dokumentovaného snímku. Význam vychází z přečtených spotřebitelů a dřívějších izolovaných kontrol politiky, hlídače, šablon a čtečů. Převzetí dřívějších výsledků nezvyšuje počet provedených kontrol. Reálné prostředí, tajné hodnoty, zprávy nebo infrastruktura se tím neověřovaly.
