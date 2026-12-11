# Co telefon uklízí při přepnutí účtu

[Technická příručka](README.md) · [Účet a vlastní data](../uzivatel/ucet-a-data.md) · [Obnova nastavení](obnova-nastaveni.md) · [Úplná reference úklidu](../reference/mobile/uklid-uctu.md) · [Zabezpečení a identity](bezpecnost.md)

Úklid osobního nastavení je jedna část přechodu mezi dvěma známými různými účty. Sám neodhlašuje server, nemaže zdravotní databázi a nepřepisuje šifrovací klíč. Jeho úkolem je odstranit místní volby a zbytky předchozího člověka, které by další účet neměl převzít: například prahy upozornění, poslední hodnotu pro alarmovou bránu, čekající korekci, nastavení per a rozvržení přehledu.

## Kdo a kdy ho volá

`_reconcileAccount` odvodí nové ID z access tokenu a vyhledá `AccountScope`. Nečitelný token nebo chybějící scope ji ukončí. Současný helper porovnává server i ID: jiná známá ID znamenají přepnutí, stejně jako stejné ID na dvou známých různých serverech. Chybějící staré ID nebo při shodném ID neznámý server mají kompatibilitní větev bez tohoto úklidu. Před uložením tokenu má v běžném přihlašovacím toku proběhnout [pojistka neodeslaných dat](prihlaseni-mobilu.md#pojistka-před-uložením-tokenu). Při povoleném přepnutí následně stop sběračů, místní CGM přístupy, DB, kurzory, fotografie a cache; pak `AccountSwitchCleanup.smazOsobniNastaveni`. Po návratu se aktivní ID změní v paměti a setter se je pokusí uložit; chybu preferencí loguje bez vyhození. Při známém cíli následuje pokus o server a klíč izolátu. Tento text mění vysvětlení calleru, nikoli níže uvedené jednotlivé úklidové seznamy a jejich důkazy.

Neodeslané místní záznamy starého účtu se v tomto přechodu nepokouší odesílat tokenem nového účtu. Serverový Dexcom starého účtu zde není odpojen: jde o místní úklid a token už patří jinému člověku. Podrobné ověření celého autentizačního průchodu je od tohoto modulu oddělené.

```mermaid
flowchart TD
    A[Povolené přepnutí kombinace server a ID] --> B[Volající: zastavení sběračů a místní CGM přístupy]
    B --> C[Volající: zdravotní DB, kurzory, fotografie, cache]
    C --> D[Načíst ID per před smazáním konfigurací]
    D --> E[První zrušení připomínek]
    E --> F[Reset IOB a paměťové TTL cache]
    F --> G[Osobní prefs, markery obnovy, prefixy, katalog, čekající návrh]
    G --> H[Značka: účet změněn, čeká obnova]
    H --> I[Druhé zrušení dávkové připomínky]
    I --> J[Osobní klíče trezoru po jednom]
    J --> K[Reset rozvržení a úklid dočasných exportů]
    K --> L[Volající: nastavit ID v paměti, zkusit uložit ID a klíč serveru]
```

Šipky ukazují pořadí, **nikoli jednu atomickou transakci**. Některé chyby se zachytí a další části pokračují. Selhání v jednom bloku může přeskočit jeho zbývající operace.

## Rozdělení dat a zachované položky

Modul výslovně uvádí 52 osobních klíčů běžných preferencí, 7 osobních prefixů, 10 markerů obnovy a 53 osobních klíčů trezoru. Doplňuje 5 klíčů katalogu pomoci při hypoglykémii a 4 klíče čekajícího návrhu dávky. Seznam 10 klíčů zařízení slouží klasifikaci a testům; úklid nemaže vše ostatní. **Neznámý klíč zůstane také**, pokud nespadá do mazacího seznamu nebo prefixu.

APK 1.46.0+60 (u majitele od 12. listopadu 2026), APK 1.46.2+62 nainstalované 17. listopadu 2026 i současný kód repozitáře (RUN5-NAL N3, `1d4fc0e2`; starší APK 1.41.0+55 jej neobsahuje) přidávají mezi osobní preference `sensor_sessions_v1` a `sensor_sessions_owner_user_id`, tedy místní evidenci senzorů a jejího vlastníka. Čekající serverová smazání senzorů zůstávají, protože jsou uložená pod id účtu. Evidenci nového účtu obnoví [obnova do prázdna](senzorove-relace-sluzba.md#prepnuti-uctu-n3); glukózové alarmy se touto evidencí neřídí.

Zachovává se mimo jiné evidence databázového klíče a karantény, migrační značka prahů, akcentní barva, volba zobrazení prostřiku a výchozí rozbalení rozpisu dávky. Databázový klíč `db_sqlcipher_key` a jeho verzované sloty nejsou osobní tajemství k mazání při běžném přepnutí. Data v otevřené databázi maže jiná metoda volajícího. Tento modul neprovádí celkové `prefs.clear()` ani celkové smazání zabezpečeného úložiště.

Některé názvy odstraněných integrací zůstávají ve **seznamu úklidu**. To neznamená, že je aplikace dnes nabízí. Starší instalace mohla ponechat jejich adresy či tokeny; nový účet je nemá zdědit. Přesný současný seznam na konci kapitoly popisuje odstranění pozůstatků, nikoli návod používat historickou integraci.

IOB kalkulačka se resetuje do dosud nenačtených parametrů; disková cache jejích osobních parametrů se maže mezi běžnými preferencemi. Nejde o novou klinickou volbu DIA nebo vrcholu. Zobrazení následného upozornění a náhradního výpočtu má vlastní [kapitola IOB](../uzivatel/nastaveni-iob.md).

Profil přihlášení ChatGPT se maže celý pod klíčem `siwc_profil_v1`, včetně identity hosta, client_id a uložených tokenů. Jde o místní odstranění bez síťového odvolání u poskytovatele. Stejné zachytávání dílčích chyb platí i zde: při selhání smazání může profil zůstat. Větev má izolované ověření s paměťovým trezorem; skutečné přepnutí účtu a souběžná paměť služby ChatGPT mají vlastní navazující revizi.

## Připomínky a pořadí rušení

Před mazáním se z trezoru přečte `pen_configs`. Pro každé platné neprázdné penId se odvodí dvě ID: `4000 + abs(hashCode % 1000)` pro náplň a `5000 + abs(hashCode % 1000)` pro jehlu. Duplicitní výsledky se odstraní, ale různé identifikátory per mohou mít stejné ID. Výpočet není jednoznačné kódování sériového čísla; v kontrolované sadě 1001 různých syntetických názvů byla kolize očekávaně nalezena. Nebyla tím vyzkoušena skutečná kolize oznámení na telefonu.

| Skupina | Volaná cesta |
|---|---|
| Dávková připomínka | `disarmAll`, potom samostatné cancel pro 4500 a 7001–7007 |
| Tlak a lékařská kontrola | `ScheduledNotificationQueue.cancel` pro 42, 50, 51 |
| Pizza připomínka | `PizzaEffectReminderService.cancelReminder` |
| Náplně a jehly | Fronta pro ID odvozená z per ještě před smazáním konfigurací |
| Konec životnosti senzoru | `SensorReminderService.cancelAll` |
| Dávková připomínka po smazání prefs | Druhé `zrusVseVcetnePevnychId`, aby mezitím neobnovený budík nepřežil přechod |

Předanou notifikační bránu používají explicitní rušení dávkových ID a fronta. Pizza a nově vytvořená služba senzorových připomínek používají vlastní závislosti. První načtení prefs pro `disarmAll` je globální, zatímco hlavní metoda dovoluje samostatné `prefsInstance`; testovací nosič musí tento rozdíl respektovat. Nejde o příkaz zrušit všechna systémová oznámení ani o vypnutí glykemických alarmů touto tabulkou.

Každý rušicí krok má samostatný catch a další pokračují. Argumenty a pořadí byly ověřeny se zaznamenávajícími náhradami. To nedokládá, že systém Android skutečně zrušil budík nebo již zobrazenou notifikaci.

Parser konfigurací používá celý `PenConfig.fromJson`, nejen penId. Nemapovou položku či prázdné ID přeskočí, ale výjimka v pozdější mapě vrátí prázdný seznam za celý vstup. Například text místo číselného `cartridgeFullU` u druhého pera zahodí i již získaná ID prvního pera. Ostatní skupiny rušení a úklid pokračují; perům se v takovém případě odvozená ID nepředají.

## Co znamená chyba úklidu

Běžné preference se mažou v jednom try bloku. Výjimka prvního remove tedy přeskočí další osobní klíče, markery obnovy, prefixy i závěrečný zápis `accountSwitchedAt`. Pak se přesto provede druhé zrušení připomínky, mazání trezoru a reset rozvržení. Naopak samotný návrat `false` z remove se nevyhodnocuje: další kroky a marker přepnutí mohou pokračovat i při ponechaném klíči.

Klíče trezoru se mažou každý ve vlastním try. Chyba jedné položky ji může ponechat, ale nepřeskočí další položky. Ostatní fáze rovněž mají vlastní zachycení chyb. Metoda nemá strukturovaný návrat výsledku a na konci vypíše obecný log o úspěšném úklidu i po zachycených chybách. Tento log není dostatečný důkaz, že telefon je pro nový účet zcela čistý.

Popsané větve byly vyvolány umělými výjimkami a false výsledky v paměti. Neprokazují, že konkrétní telefon při přepnutí selhal. Pro úplné převzetí izolace zbývá společný průchod autentizace, generace, platformního úložiště, sběračů a alarmových služeb. Také [obnova nastavení](obnova-nastaveni.md) má vlastní meze během asynchronního zápisu.

## Exporty a hodinová lhůta

`adresarExportu` pouze sestaví `<temp>/exports`; adresář nemusí existovat a samo jeho určení ho nevytvoří. `smazExporty` při přepnutí účtu zkusí odstranit všechny **přímé soubory** této složky. Nepostupuje do podadresářů, nerozebírá ZIP, nemaže rodičovskou dočasnou složku a ignoruje položky, které nejsou File.

Průběžný úklid se vstupem `starsiNez` používá modifikační čas souboru. Hodinová konstanta není pevný čas od požadavku serveru ani životnost sdílené kopie. Soubor se odstraní jen pokud `lastModified < nyní − lhůta`; přesná rovnost zůstane. Chyba jedné položky ji přeskočí, chyba seznamu ukončí běh s počtem dosud úspěšně odstraněných souborů. Nenalezený adresář znamená nulu.

Přečtená `purgeLocalAccountData` volá úklid exportů také při odstranění účtu, ale přímo nevolá celý `smazOsobniNastaveni`. Proto nelze seznam všech kroků přepnutí mechanicky připsat každé formě odhlášení nebo výmazu. Kopie exportu uložená jinde nebo již předaná aplikaci pro sdílení nepodléhá tomuto úklidu.

## Přesné seznamy pro správce a vývojáře

Následují názvy klíčů z implementace, nikoli jejich skutečné hodnoty. Při přidání nové osobní preference je potřeba posoudit její životní cyklus; samotná přítomnost v `PrefKeys` automaticky nepřidá úklid.

### Osobní běžné preference

`notif_low_enabled`, `notif_high_enabled`, `notif_low_threshold`, `notif_high_threshold`, `notif_signal_loss_enabled`, `notif_signal_loss_minutes`, `bgcgm_low_threshold`, `bgcgm_high_threshold`, `bgcgm_signal_loss_enabled`, `notif_rising_enabled`, `notif_falling_enabled`, `notif_rapid_rise_enabled`, `notif_rapid_fall_enabled`, `notif_slow_fall_enabled`, `notif_rising_threshold`, `notif_falling_threshold`, `notif_rapid_rise_threshold`, `notif_rapid_fall_threshold`, `notif_slow_fall_threshold`, `notifications_enabled`, `background_monitoring_enabled`, `bgcgm_enabled`, `bgcgm_reenable_after_login`, `cgm_priority_mode`, `cgm_preferred_source`, `cgm_priority_prompt_snooze_until`, `cgm_libre_tz`, `data_source_contradiction_state`, `data_source_contradiction_last_check`, `data_source_intents_cache`, `hc_fg_last_sync_at`, `hc_backfilled_through_day`, `hc_backfill_empty_day_attempts`, `hc_last_backfill_at`, `dexcom_login_failed_at`, `cgm_source_disconnected_notified_at`, `cgm_no_live_source_at`, `bg_backend_token_unavailable_at`, `bg_backend_token_fault_code`, `vynucene_odhlaseni_at`, `server_prihlaseni_vyprsi_at`, `bg_obnova_odmitnuta_pocet`, `vynucene_odhlaseni_na_pozadi_at`, `fab_akce_poradi_v1`, `fab_akce_tip_zobrazen`, `odmitnute_glykemie_potvrzeno_v1`, `post_meal_threshold`, `post_meal_threshold_pending`, `cgm_priority_pending_push_v1`, `health_data_source_pending_push_v1`, `iob_parametry_cache_v1`, `u14_dvoji_zapis_dve_davky_v1`, `sensor_sessions_v1`, `sensor_sessions_owner_user_id`. Poslední dvě položky jsou jen v současném kódu repozitáře (N3).

### Osobní prefixy — maže se libovolná shodná začáteční část názvu

`cgm_last_alarm_ts_`, `bgcgm_prev_alarm_value_`, `insulin_dose_`, `bp_reminder_`, `pizza_pending_`, `insulin_low_nezapsana_vymena_`, `insulin_needle_nezapsana_vymena_`.

### Markery obnovy

`app_settings_pull_ok_at_ms`, `app_settings_pull_attempt_at_ms`, `app_settings_pull_error_code`, `app_settings_pull_failures`, `app_settings_pull_server_empty`, `app_settings_seeded_default_keys`, `app_settings_local_change_at_ms`, `app_settings_pull_ok_user_id`, `app_settings_restore_incomplete_count`, `app_settings_secure_restore_failed_v1`.

### Katalog pomoci při hypoglykémii

`rescue_catalog_items`, `rescue_catalog_suggestions`, `rescue_catalog_owner_user_id`, `rescue_catalog_dirty`, `rescue_catalog_pending_deletes`.

### Čekající návrh dávky

`pending_bolus_suggestion_id`, `pending_bolus_suggestion_ts`, `pending_bolus_suggestion_druh`, `pending_bolus_suggestion_druh_id`.

### Osobní zabezpečené položky

`wizard_completed`, `wizard_progress_step`, `user_language`, `glucose_unit`, `theme_mode`, `default_chart_range_hours`, `glucose_target_low`, `glucose_target_high`, `pen_type`, `sensor_type`, `alarm_hypo_enabled`, `alarm_hypo_threshold`, `alarm_hyper_enabled`, `alarm_hyper_threshold`, `alarm_rapid_rise_enabled`, `alarm_rapid_fall_enabled`, `alarm_snooze_minutes`, `alert_rising_threshold`, `alert_falling_threshold`, `rapid_rise_rate`, `slow_rise_rate`, `notifications_enabled`, `post_meal_check_enabled`, `upozorneni_korekce_enabled`, `biometric_auth_enabled`, `biometric_email`, `biometric_password`, `crash_reporting_enabled`, `pen_configs`, `pen_pending_deduct`, `pen_auto_prime`, `pen_auto_prime_marks`, `libre3_sensor_uid`, `libre3_patch_info`, `libre3_account_id`, `libre3_ble_pin`, `libre3_ble_address`, `libre2plus_sensor_uid`, `libre2plus_patch_info`, `libre2plus_ble_address`, `ha_webhook_url`, `influxdb_url`, `influxdb_token`, `nightscout_url`, `connection_mode`, `juggluco_bridge_enabled`, `cgm_smoothing_enabled`, `next_appointment_at_ms`, `last_sync_error`, `pen_unknown_doses`, `dashboard_layout_v1`, `dashboard_garmin_slots_v1`, `siwc_profil_v1`.

### Výslovně klasifikované položky zařízení

`notif_thresholds_migrated_v1`, `secure_storage_reset_at`, `db_key_created_at`, `db_key_lost_at`, `db_quarantine_path`, `db_quarantine_at`, `db_key_active_slot`, `app_accent_color`, `show_pen_prime`, `show_bolus_breakdown`.

## Ověření a platnost

Všech 12 definic modulu má současnou referenci. Dne 20. října prošlo deset nových izolovaných kontrol celého původního těla s RAM preferencemi, trezorem, souborovými objekty a službami připomínek. Scénáře se zaměřily na oba nové osobní klíče, zachování položek zařízení a chybové větve. Dřívější podrobné kontroly ostatních metod mají zachovanou datovanou evidenci; nejsou znovu započtené. Nebyl smazán skutečný export ani osobní údaj. Testy prokazují vymezené větvení služby, nikoli úplné přepnutí účtu v Androidu.

**ID:** `MOD-ACCOUNT-CLEANUP`. [Doložené vydání](../zmeny/vydani.md). Časová osa a aktuální otisky zůstávají v pracovní evidenci; historické důvody nejsou další aktivní uživatelské funkce.

Současný seznam odstraňuje konfigurace per i značky prostřiků, ale ne klíč pen_configs_owner_user_id. [Zálohovací služba per](pera-zaloha-a-barvy.md) popisuje doložený důsledek při prázdné obnově a následném přidání pera nového účtu.

[Sdílená AsyncTtlCache](mobilni-cache.md) kontroluje generaci při vracení záznamu novému calleru. Clear/invalidate ani změna generace neruší Future již vrácený dřívějšímu calleru. Jeho následné použití potřebuje vlastní kontrolu scope; samotné vyprázdnění mapy není zrušením požadavku.

Podrobnosti jednoho z mazaných klíčů vysvětluje [profil ChatGPT](chatgpt-profil-a-stavy.md). Smazání celého profilu při změně účtu GlucoBite má širší místní účinek než běžné odhlášení ChatGPT, které ponechává identitní nápovědu.


## Osobní rozhodnutí a přihlašovací datum

Osobní seznam zahrnuje také datum serverového přihlášení, čítač odmítnutí obnovy a hlášení odhlášení na pozadí. AuthApi ukládá datum již před změnou známého účtu, takže tento úklid může odstranit i právě přijatý nový údaj; další refresh jej může obnovit. [Přihlašovací tok](prihlaseni-mobilu.md) vysvětluje pořadí.

[Uspořádání nabídky plus](nabidka-akci.md) a její tip patří k účtu. Naproti tomu [výchozí rozbalení rozpisu](rozpis-davky.md) je zachovaná volba zařízení.

Místní odpovědi [„dvě dávky“](dvoji-zapis-davky.md) a [potvrzení odmítnuté glykémie](glykemie-uloziste-a-odmitnuti.md) se mažou ve stejném osobním bloku. Jejich odstranění platí při úspěšné fázi preferencí; výjimka dřívější položky může oba klíče ponechat. Samotný false návrat odstranění nebrání zápisu značky přepnutí účtu.

## Historie oznámení a čekající klepnutí

Současný seznam ani prefixy neuvádějí notif_history_v1 a tři klíče notif_pending_open_id/ts/payload. Jejich řádky nemají vlastní identitu či generaci účtu. Úklid proto nedokládá odstranění textů ani předání klepnutí předchozího člověka. Jde o zdrojově doloženou chybějící vazbu; nový úplný průchod změnou účtu se neprovedl. [Výklad historie a hranice účtu](historie-a-klepnuti.md#ucet) popisuje přesný rozsah.
