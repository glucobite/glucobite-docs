# Darovací balíček: výběr dat, pseudonymizace a formát

[Celý technický tok](darovani-dat-balicky.md) · [Úplná reference převodů](../reference/backend/darovani-dat-format.md) · [Provoz a ochrana outboxu](../provoz/darovani-dat-exporter.md)

Formát `glucobite-donation` verze **1.1.0** převádí povolenou kopii údajů do JSON dokumentů, doplní původ a meze dat, vytvoří ZIP a zašifruje jej pro veřejné age příjemce. Sestavení formátu neprovádí léčebné doporučení ani nové měření. Síťové předání zajišťuje samostatná [odesílací služba](darovani-schrankou.md). Verze exporteru je samostatná konstanta 1.0.0; verzi aktuálního backendu dokládá [evidence vydání](../zmeny/vydani.md).

<a id="datovy-katalog"></a>
## Přesný datový katalog

Sloupce níže jsou povolené **vstupy čtečky**, nikoli slib stejnojmenného veřejného pole. Technická ID, change klíče a původní časy se používají pro kurzor a pseudonymizaci; jejich původní hodnoty se obecně nepředávají jako interní identifikátory. Hodnoty mohou dále projít popsanými filtry a mappery. Sloupcový výběr neznamená ověřenou anonymitu textového obsahu.

| Kategorie | Výchozí stav | Jádro | Výstup | Co zahrnuje |
|---|---|---|---|---|
| `glucose` | Zapnuto | Ano | `entries.json` | CGM glykémie (mmol/L) |
| `insulin` | Zapnuto | Ano | `treatments.json` | dávky inzulinu |
| `carbs` | Zapnuto | Ano | `treatments.json` | sacharidy a názvy jídel (bez poznámek a fotek) |
| `macros` | Vypnuto | Ne | `treatments.json` | tuky, bílkoviny, vláknina, kcal |
| `rescue` | Zapnuto | Ano | `treatments.json` | záchranné sacharidy při hypo |
| `profile` | Zapnuto | Ano | `profile.json`, `subject.json` | nastavení v čase a omezené údaje o dárci |
| `sensors` | Zapnuto | Ano | `treatments.json` | výměny senzoru (bez sériových čísel) |
| `bolus_suggestions` | Vypnuto | Ne | `treatments.json` | návrhy dávky a co jste s nimi udělali |
| `iob` | Vypnuto | Ne | `devicestatus.json` | uložený aktivní inzulin |
| `alerts` | Vypnuto | Ne | `gb_alerts.json` | upozornění (jen typ a výsledek, bez textů) |
| `garmin` | Vypnuto | Ne | `garmin.json` | Garmin: denní souhrny a aktivity (bez ID zařízení) |
| `oura` | Vypnuto | Ne | `oura.json` | Oura: spánek, readiness, tep (bez oura_id a surových dat) |
| `health_connect` | Vypnuto | Ne | `health_connect.json` | Health Connect: denní souhrny a tep (bez názvů aplikací) |
| `body` | Vypnuto | Ne | `body.json`, část `subject.json` | váha na celé kg, HbA1c v %, výška po 5 cm |
| `cycle` | Vypnuto | Ne | část `subject.json` | stav těhotenství pouze se zvláštním účinným souhlasem |

Projektové rizikové štítky jsou low pro většinu kategorií, medium pro glukózu, sacharidy a body a high pro Garmin, Oura, Health Connect a cycle. Jsou součástí vlastního katalogu, nikoli nezávislou klasifikací právního nebo klinického rizika.

### `glucose`: povolené zdroje

- `glucose_readings`: `id`, `value`, `timestamp`, `source`, `quality_flag`, `is_calibration`, `is_deleted`, `change_txid`, `change_seq`.

### `insulin`: povolené zdroje

- `insulin_doses`: `id`, `amount`, `insulin_type`, `insulin_subtype`, `source`, `timestamp`, `meal_event_id`, `bolus_suggestion_id`, `pizza_label`, `is_prime`, `is_deleted`, `created_at`, `updated_at`, `change_txid`, `change_seq`.

### `carbs`: povolené zdroje

- `meal_events`: `id`, `timestamp`, `nutrition_carbs_g`, `nutrition_source`, `estimated_carbs`, `category_snapshot`, `meal_name_snapshot`, `source`, `deleted_at`, `change_txid`, `change_seq`.

### `macros`: povolené zdroje

- `meal_events`: `nutrition_fat_g`, `nutrition_protein_g`, `nutrition_fiber_g`, `nutrition_kcal`.

### `rescue`: povolené zdroje

- `rescue_events`: `id`, `timestamp`, `carbs_grams`, `carbs_source`, `carb_type`, `unit_type`, `amount`, `is_deleted`, `change_txid`, `change_seq`.

### `profile`: povolené zdroje

- `user_profile_history`: `user_id`, `entity`, `field`, `new_value`, `change_kind`, `changed_at`, `valid_from`, `known_valid_since`, `reason`.
- `user_profiles`: `icr`, `isf_manual`, `target_low`, `target_high`, `target_postmeal`, `post_meal_threshold`, `carbs_max_g`, `eating_window_start`, `eating_window_end`, `timezone`.
- `user_iob_settings`: `insulin_subtype`, `dia_min`, `peak_min`, `source`, `created_at`, `revoked_at`.

### `sensors`: povolené zdroje

- `sensor_sessions`: `id`, `started_at`, `ended_at`, `sensor_type`, `expected_duration_days`, `is_deleted`, `updated_at`.

### `bolus_suggestions`: povolené zdroje

- `bolus_suggestions`: `id`, `created_at`, `suggested_dose`, `actual_dose`, `observed_dose`, `override_amount`, `correction_dose`, `iob_adjustment`, `trend_adjustment`, `current_cgm`, `current_iob`, `current_trend`, `isf_used`, `target_used`, `confidence`, `guardrails_triggered`, `druh`, `delayed_absorption`.

### `iob`: povolené zdroje

- `iob_timeline`: `id`, `timestamp`, `iob_value`, `calculation_basis`.

### `alerts`: povolené zdroje

- `notification_log`: `id`, `type`, `fired_at`, `cgm_value`, `threshold`, `outcome`.
- `missed_bolus_events`: `id`, `meal_event_id`, `timestamp`, `cgm_rise_mmol`, `severity`, `confirmed`.

### `garmin`: povolené zdroje

- `garmin_daily_data`: `id`, `date`, `steps`, `step_goal`, `body_battery_high`, `body_battery_low`, `avg_stress`, `max_stress`, `sleep_duration_seconds`, `sleep_score`, `deep_sleep_seconds`, `light_sleep_seconds`, `rem_sleep_seconds`, `resting_heart_rate`, `avg_spo2`, `min_spo2`, `spo2_measurements`, `calories`, `avg_respiration_rate`, `min_respiration_rate`, `floors_climbed`, `active_minutes`, `distance_meters`, `updated_at`.
- `garmin_activities`: `id`, `started_at`, `ended_at`, `duration_s`, `sport`, `sub_sport`, `distance_m`, `updated_at`.

### `oura`: povolené zdroje

- `oura_daily_sleep`: `id`, `date`, `score`, `score_legacy_readiness`, `total_sleep_seconds`, `deep_sleep_seconds`, `rem_sleep_seconds`, `light_sleep_seconds`, `awake_seconds`, `bedtime_start`, `bedtime_end`, `average_heart_rate`, `lowest_heart_rate`, `average_hrv`, `temperature_deviation`, `temperature_trend_deviation`, `spo2_average`, `created_at`.
- `oura_daily_readiness`: `id`, `date`, `score`, `temperature_deviation`, `temperature_trend_deviation`, `activity_balance`, `body_temperature`, `hrv_balance`, `previous_day_activity`, `previous_night`, `recovery_index`, `resting_heart_rate`, `sleep_balance`, `created_at`.
- `oura_heartrate`: `id`, `timestamp`, `bpm`.

### `health_connect`: povolené zdroje

- `health_connect_daily`: `id`, `date`, `steps`, `sleep_duration_seconds`, `sleep_deep_seconds`, `sleep_rem_seconds`, `sleep_light_seconds`, `resting_heart_rate`, `avg_heart_rate`, `avg_spo2`, `calories`, `updated_at`.
- `health_connect_hr_readings`: `id`, `timestamp`, `heart_rate`.

### `body` a `cycle`: povolené zdroje

- `weight_readings` a `hba1c_readings`: `id`, `measured_at`, `value`, `is_deleted`, `updated_at`.
- `user_profiles.height_cm`: vstup zaokrouhlené výšky pro body; přesná hodnota není výstupem subject.json.
- `user_profiles.pregnancy_status`: vstup pro cycle se samostatným souhlasem.

### Subjekt dárce navázaný na `profile`

Výstup obsahuje pásma věku a délky diabetu k referenčnímu dni, povolené pohlaví, léčebnou kategorii MDI odvozenou z rozsahu aplikace a seznamy používaných inzulinů, typů senzorů a CGM zdrojů. Narození ani rok diagnózy nejsou výstupní pole. Pásma a jejich zmrazení popisuje [samostatný technický výklad](darovani-udaje-o-darci.md).

Seznamy nejsou seznamem pouze právě aktivních zařízení v období balíčku. Inzulinová čtečka vyřadí smazané dávky a prostřiky, nefiltruje zde však source=mock. Typy senzorů nejsou omezené na aktivní či nesmazané relace. CGM zdroje vyloučí null a mock, nepoužívají zde ale stejný filtr smazání, kalibrací a okna jako běžné CGM události. Mohou proto zahrnovat dříve používané typy. Následná pseudonymizace tuto mapu pouze mělce zkopíruje, nepřidává jejím hodnotám další HMAC nebo časový posun.

Profilová historie má vlastní ORM čtečku a pevný seznam jedenácti sledovaných polí. Exportní wrapper navíc vyřazuje `timezone` a `data_source_preferences` z profilových hodnot; zóny zpracovává samostatně. Katalogový seznam zde proto není zárukou, že všechny skutečné dotazy používají doslovně jen tuto jednu deklaraci. Podrobnosti zachovává [reference čtečky](../reference/backend/darovani-dat-cteni.md).

### Co se nevybírá

Poznámky, fotografie, vlastní názvy kategorií jídel, aliasy jídel, lékařské soubory, přihlašovací údaje, tokeny, sériová čísla per či senzorů a původní identifikátory zařízení nejsou výstupním cílem v1. Váha a HbA1c jsou nyní výjimkou z dřívějšího vyloučení tělesných údajů: patří do dobrovolné body kategorie. Krevní tlak, lékařské dokumenty, obecné laboratorní výsledky, odvozené reporty, zásoby, celé volné app settings a surové Garmin vzorky zůstávají výslovně vyloučené. Samotná tabulka donation_server se neexportuje; předat se může jen její náhodné společné označení při opt-in. Úplný seznam vyloučených tabulek a důvodů je v [referenci identity a výběru](../reference/backend/darovani-dat-identita-a-souhlas.md#vyloucene-tabulky).

**Výjimkami z obecného tvrzení o odstranění textu jsou názvy jídel a výslovně zapnutý kontaktní e-mail.** E-mail vstupuje do meta.contact, nikoli do každé zdravotní události. Čtečka bere `meal_name_snapshot` do `food_name`, mapper předá pravdivou hodnotu jako `gb_food_name` po `str` a omezení na 255 znaků. Jde o název konkrétní zaznamenané události, nikoli export celého katalogu. Tento text může sám obsahovat osobní údaj vložený uživatelem; kód nedělá jeho významové rozpoznání. Současný český souhlas názvy výslovně zahrnuje a poznámky vylučuje. Starší pracovní věta „bez názvů jídel“ a starší transportní fixture nejsou platnou specifikací dnešního obsahu.

Vlastní kategorie jídla se normalizuje NFKD a odstraní se diakritika. Šest známých českých jmen se převádí na breakfast/lunch/dinner/snack/drink/quick_carbs; neznámé jméno dá other. Jméno jídla touto normalizací neprochází.

## Filtry a zachování uložených hodnot

Sekvenční řádky nejprve řeší soft delete a náhrobek. Teprve potom vynechají source=mock, záznam bez času, kalibrační nebo bezhodnotovou glukózu a dávku označenou jako prime. Dávkové `edited` vzniká porovnáním updated_at > created_at, pokud oba časy existují. Není to informace o konkrétním autorovi opravy.

Záchranné sacharidy předávají uložené gramy a jednotku; exporter je znovu nepřepočítává z počtu kusů. Také uložené návrhy dávky, IOB a výsledky upozornění se předávají jako zaznamenaná data, nikoli jako nově ověřené rozhodnutí. Celé SQL COUNT předběžného náhledu nemusí stejné filtry použít.

<a id="calc-donation-identity"></a>
## CALC-DONATION-IDENTITY: stabilní identita a UID

Nová identita má náhodný donor UUID, náhodný HMAC klíč o 32 bajtech, jeden časový posun a nezávislý odvolací kód. HMAC UID se počítá jako prvních 32 hex znaků HMAC-SHA-256 nad UTF-8 řetězcem `tabulka:zdroj_id`, tedy 128 bitů výstupu. Jmenný prostor tabulky odděluje stejná číselná ID různých zdrojů. Konstrukci HMAC a možnost zkrácení výstupu popisuje informační [RFC 2104, oddíly 2 a 5](https://www.rfc-editor.org/rfc/rfc2104). Volba SHA-256, prvních 128 bitů a formátu vstupu je konkrétní pravidlo tohoto projektu; citace sama nepotvrzuje bezpečnou správu jeho klíčů nebo ověření celé implementace. Dvě vazby na jídlo a bolusový návrh se převádějí stejným helperem bez nového DB vyhledávání.

Odvolací kód vzniká z dvaceti náhodných bajtů, base32 bez paddingu, v osmi skupinách po čtyřech znacích. Má 32 písmen/číslic a sedm oddělovacích pomlček. Důkaz odvolání je SHA-256 nad přesným `gb-revoke-v1:` plus kód; helper nepřidává trim ani změnu velikosti písmen. Důkaz v manifestu není samotný kód.

Tajemství se ukládá přes sdílený field_crypto obal. Při čtení se odmítne nerozšifrovaný `_enc` obal, zkontroluje se base64 a délka klíče, celočíselný nebool záporný násobek sedmi a textový kód. Čtení nekontroluje celý generovaný rozsah posunu nebo neprázdnost/tvar kódu. Platný starší plaintext dict může projít strukturální kontrolou; chyba nemá vytvořit náhradní tajemství.

[Fernet API](https://cryptography.io/en/stable/fernet/) popisuje autentizované šifrování jedním tajným klíčem a důsledky jeho ztráty. Viditelný čas tokenu ani API samy neposkytují důkaz správné správy klíče projektu. Zde nebylo ověřováno skutečné `DATA_ENCRYPTION_KEY`, dostupnost starých obalů nebo bezpečná rotace; služby pro to nemají obecný migrační postup.

<a id="calc-donation-time-shift"></a>
## CALC-DONATION-TIME-SHIFT: čas, pásmo a DST

Generátor vybírá `shift_days = -7 × k`, kde k je celé číslo od 52 do 520 včetně. Jde o -364 až -3640 dnů, nikoli přesně jeden až deset kalendářních roků. Pevný týdenní krok zachovává den v týdnu. Naivní původní datetime se vykládá jako UTC; známý offset původní události se určí přes její historické pásmo, případně fallback.

Časový posun mění UTC okamžik o pevné násobky 86400 sekund. ISO výstup se pak vyjádří **pevným offsetem původní události**, ne novým výpočtem IANA pravidel na posunuté datum. Přenášený místní čas a offset tak odpovídají použitému pravidlu, ale nemusejí odpovídat občanskému pásmu daného posunutého dne. Datum denního souhrnu se posouvá samostatně o celé dny; pomocné časy spánku se převádějí jako časy.

Metadata uvádějí `dst_reveals_shift=true`. Vzorec změn letního času může prozradit informace o posunu; toto pole není důkaz, že každý konkrétní dataset lze nebo nelze jednoznačně znovu přiřadit. Historie pásma může být neznámá a první známá hodnota se používá i zpětně s výslovnou mezerou důkazu.

Pseudonymizace proto není slib anonymity. [Definice pseudonymizace v GDPR, čl. 4 odst. 5](https://eur-lex.europa.eu/legal-content/ENG/ALL/?uri=celex%3A32016R0679) odlišuje údaje, jejichž přiřazení vyžaduje další odděleně chráněnou informaci. Citovaná definice neurčuje právní titul tohoto projektu, úplné splnění GDPR ani přijatelnost konkrétního výzkumného použití. Zdravotní průběh a názvy jídel mohou i po odstranění přímých identifikátorů zůstat citlivé.

<a id="calc-donation-nightscout"></a>
## CALC-DONATION-NIGHTSCOUT: podoba JSON

| Soubor | Hlavní obsah a podmínka |
|---|---|
| `entries.json` | Zapnutá glukóza: sgv, původní gb_mmol, čas, třída zdroje a kvalita. |
| `treatments.json` | Dávky, jídla, rescue, start/stop senzoru a volitelné uložené návrhy. |
| `profile.json` | Známé profilové intervaly, vlastní pole a uložené DIA/peak. |
| `subject.json` | Omezená mapa dárce, při profile a nenull modelu; body a cycle přidávají jen své povolené údaje. |
| `body.json` | Při body dva seznamy weight a hba1c, i pokud jsou prázdné. |
| `devicestatus.json` | Volitelná uložená IOB časová řada. |
| `gb_alerts.json` | Volitelné typy/výsledky upozornění a missed bolus; bez textu notifikace. |
| `garmin.json` | Volitelné souhrny a aktivity. |
| `oura.json` | Volitelné souhrny spánku/readiness a tep. |
| `health_connect.json` | Volitelné denní souhrny a tep. |
| `deleted.json` | Vždy přítomná kolekce pseudonymních náhrobků; pokrývá soft delete, nikoli nepozorované hard delete. |
| `meta.json` | Jednotky, pokrytí, počty vynechání, verze, souhlasová metadata a meze. |
| `preview.txt` | Náhled skutečných datových bajtů a vzorky. |
| `manifest.json` | Identita balíčku, seznam členů/hashes/bytes/counts, formát, příjemci a odvolací důkaz. |

Jde o Nightscout kompatibilní podobu s projektovými `gb_*` rozšířeními, nikoli prokázanou kompatibilitu se všemi verzemi cizího klienta. Volitelný soubor se vytváří podle kategorií, i když může mít prázdný obsah. Subject navíc vyžaduje nenull model. Souhrnné counts při výrobě vynechávají subject i meta; smíšený objekt subject má v seznamu souborů počet records=None. Celkový počet zobrazený uživateli proto není počtem všech polí nebo hodnot dárce v archivu. Přesné podoby jednotlivých mapperů jsou v [referenci](../reference/backend/darovani-dat-format.md).

### Odvozená čísla a chybějící hodnoty

Glukózové `sgv = floor(mmol × 18.0 + 0.5)` dává celé mg/dL. Původní mmol hodnota jde samostatně do `gb_mmol`; neprovádí se nový léčebný výpočet. `MMOL_NA_MGDL` je importovaný alias společného `MGDL_PER_MMOL`, nikoli další nezávisle nastavitelná hodnota. Stejný faktor deklaruje `meta.json.conversion_factor` i schéma meta. Mobilní UserSettingsService sdílí číselný faktor 18,0, ale používá vlastní přesné zaokrouhlení; [místní nastavení jednotek](mistni-nastaveni.md) nejsou popisem téhož exportního mapperu. Čtečka None glukózu vynechává, ale nenumerický/nekonečný vstup může v mapperu nebo JSON serializaci selhat. Exporter tu nemá nový fyziologický filtr.

`Decimal` se převádí na float, což obecně není matematicky bezeztrátové. Ve standardním profile slotu je při jednom unikátním DIA ne-long inzulinu použito `round(dia_min / 60, 4)` hodin; jinak je dia=None s důvodem. Všechny profilové sloty mají čas 00:00, basal je prázdný seznam a timezone je None. Není to odvození kompletního pumpového bazálního profilu.

Výsledek uloženého návrhu: přítomný override, i nula, znamená changed; chybějící actual/suggested znamená unknown; absolutní rozdíl menší než 0.05 znamená accepted, jinak changed. `observed_dose` se pro tento výsledek nepoužívá a exporter nevytváří declined. Hrana přesně 0.05 je changed.

Nula a chybějící údaj nejsou totéž. Mappery používají `gb_missing`, ale některé klíče výslovně ponechávají s None, například quality nebo části boluscalc. Obecný příslib „všechny null se vynechají“ neodpovídá každé větvi.

Třída device má prefix glucobite a zdrojový slug o nejvýše 32 znacích ASCII a-z/0-9/underscore. Je to omezení formátu řetězce, nikoli kontrola, zda původní source nemohl nést osobní obsah.

<a id="calc-donation-body-export"></a>
## CALC-DONATION-BODY-EXPORT: váha a HbA1c

Tělesné řady používají stejný okenní přenos jako ostatní časové zdroje. Výběrovým časem je updated_at, výstupním časem measured_at. Smazaný řádek nejprve vytvoří náhrobek se stejným prostorem `tabulka:id` jako jeho původní živá událost. Jinak chybějící čas nebo hodnota vede k vynechání s důvodem; poznámky se nevybírají. Kurzory dědí [popsané meze poslední dávky](darovani-dat-balicky.md#calc-donation-read-cursors).

Váha se převádí `int(round(float(value)))` na celé kilogramy. Python round při přesné polovině volí sudé celé číslo: ručně odvozené příklady 72.5 → 72 a 73.5 → 74. Tato vlastnost se liší od zaokrouhlení glukózového sgv nahoru při polovině. HbA1c předává uloženou hodnotu v procentech; nepřevádí ji zde znovu na mmol/mol a neodvozuje klinický cíl. Obě řady nesou pseudonymní identifier, posunuté date/dateString a offset skutečné události. Přesná původní váha ani interní ID se takto přímo nepředají.

ORM modely deklarují CheckConstraint pro vstupní váhu 20–300 kg a HbA1c 3–20 %. To popisuje deklaraci modelu, nikoli zde ověřený stav databáze nebo léčebné cíle. Mapper nemá nový všeobecný fyziologický filtr přímého vstupu; nenumerický či nekonečný vstup může vyvolat chybu převodu nebo následné JSON serializace. Schéma body navíc popisuje vlastní výstupní typy; jeho existence neznamená, že je exporter před šifrováním vykonal jako validaci.

<a id="calc-donation-optional-meta"></a>
## CALC-DONATION-OPTIONAL-META: kontakt a společné označení

Při contact_opt_in a vyplněném kontaktu běžný builder předá do meta helperu contact_email; truthy argument přidá `contact.email`, jinak klíč chybí. Samotný helper opt-in, formát ani dosažitelnost adresy neověřuje. Kontakt není součástí pseudonymního HMAC převodu. Hotový balíček a jeho plaintext náhled proto mohou obsahovat tuto úmyslně identifikující adresu. Předběžný náhled tuto volitelnou metadatovou větev nepředává.

Při share_household se načte nebo jednou vytvoří serverový řádek s id=1 a náhodným označením o 32 hex znacích. Vzniká ze secrets.token_hex(16), ne z IP adresy nebo hostname. PostgreSQL větev řeší souběžné založení přes ON CONFLICT a poté záznam znovu načte; pomocník může commitnout před hotovým exportem. Toto označení sdružuje opt-in dárce stejného serveru, samo neprokazuje rodinný vztah ani členství v domácnosti. Manifest přidá household_id pouze pro truthy argument a sám už příznak souhlasu nekontroluje.

Uložení nastavení rozlišuje None a prázdný řetězec. Vypnutý kontakt e-mail vymaže; zapnutý kontakt s contact_email=None starý e-mail ponechá a prázdný řetězec jej vymaže. None u nových příznaků znamená zachovat uloženou hodnotu. Zapnutí darování kontakt/domácnost samo nepřepisuje. Změna platí pro následný zachycený obsah, nepřepisuje již hotové nebo již předané balíčky.

<a id="calc-donation-archive"></a>
## CALC-DONATION-ARCHIVE: manifest, ZIP a age

JSON bajty používají UTF-8, české znaky bez ASCII escaping, řazené klíče, kompaktní oddělovače a jeden závěrečný LF. NaN a nekonečno se přes `allow_nan=False` odmítají. Nestandardní typy bez mapper konverze mohou serializaci ukončit chybou.

Nejprve se vytvoří datové JSON a meta. Náhled se vypočte z těchto bajtů a přidá jako preview.txt. Manifest potom popisuje již existující členy, včetně náhledu. **Manifest sám není položkou svého seznamu hashů.** Obsahuje donor UUID, donation UUID, sekvenci, posunuté období, zapnuté/vypnuté kategorie, counts, verze, příjemce a důkaz odvolání. Period from/to je min/max pouze bodových událostí; nemusí popisovat období denních souhrnů, profilu a náhrobků.

Fingerprint schémat je SHA-256 seřazených řádků `název_schématu hash_bajtů LF` pro přímé `*.schema.json` ve složce v1. Přečtený stav obsahuje čtrnáct takových schémat, nově také subject.schema.json a body.schema.json. Přidání či změna jejich bajtů změní společný fingerprint, i když se starší soubory nezmění. Toto označuje kontraktní soubory; exporter **neprovádí JSON Schema validaci každého dokumentu** ani nekontroluje očekávaný počet nalezených schémat. Přijetí aktuálního fingerprintu příjemcem je oddělenou podmínkou výzkumného importeru. Schválení schema struktury subject/body samo nedokládá jejich vložení do normalizovaných výzkumných tabulek. I prázdná chybně zvolená složka by mohla dát hash prázdného řetězce.

ZIP má plochá jména bez lomítek, zpětných lomítek a jakéhokoli podřetězce `..`, řazení jmen, pevný čas 1980-01-01 a kompresi DEFLATE. Pevná metadata podporují reprodukovatelnost stejného nešifrovaného obsahu; shoda komprimovaných bajtů mezi různými runtime/zlib prostředími zde nebyla prokázána.

Exporter volá `pyrage.encrypt` s bajty ZIP a všemi vybranými příjemci. [Oficiální pyrage README](https://github.com/woodruffw/pyrage/blob/main/README.md) dokládá použité rozhraní parsování X25519 recipientu a šifrování bajtů. Projekt připíná pyrage 1.4.0; současné upstream README není důkaz instalace této verze na serveru.

[Specifikace age v1](https://c2sp.org/age@v1.1.0) popisuje zašifrovaný souborový klíč pro příjemce a šifrovaný obsah. Příjemci jsou alternativní oprávnění k dešifrování, nikoli podpis odesílatele nebo potvrzení, komu byl soubor doručen. Samotný formát nedokládá bezpečné držení soukromých klíčů, skutečnou konfiguraci a anonymitu. Výstup šifrování není deklarován deterministický.

## Odvolací archiv

`.gbrevoke` používá stejný ZIP/age obal, ale obsahuje pouze `revocation.json` a `manifest.json`. Revocation obsahuje donor UUID, přesný kód a scope=all. Manifest má kind revocation, seq=1, prázdné counts/kategorie a None pro period/preview hash. Samostatné preview.txt nevzniká. Do tohoto archivu je kód vložen uvnitř obsahu určeného k zašifrování; nemá se logovat ani veřejně ukazovat jako příklad.

U běžného datového balíčku `gb_meal_names=true`, u odvolacího false. Připravený odvolací soubor není potvrzení, že příjemce údaje smazal. Přesnou vazbu na import a výmaz musí doložit jeho vlastní postup.

## Konkrétní referenční situace podle kódu

Tyto situace jsou ručně odvozená vysvětlení větví. **Nebyly v dokumentačním běhu vykonány** a nepředstavují potvrzení konkrétní DB, telefonu, šifrování nebo výmazu.

| Situace | Očekávání podle implementace | Podmínky a meze |
|---|---|---|
| vygenerovaný posun, k=52 a k=520 | -364 a -3640 dnů; oba násobky 7. | Přesná celočíselná mez, bez odečtu skutečné náhodnosti. |
| stejný key a přesně stejné table:id | Stejné UID; jiná tabulka nebo suffix změní vstup HMAC. | Žádný nový HMAC výpočet ani výpis klíče. |
| odvolací code s jiným whitespace nebo case | Jiný vstup SHA důkazu; helper nepřidává normalizaci. | Žádný skutečný kód. |
| decrypt výsledek dict s klíčem _enc | TajemstviNecitelne; nevygeneruje nový HMAC klíč. | Strukturální odvození. |
| shift bool, klíč 32B | Odmítnutí bool přestože bool je podtřída int. | Bez dešifrování skutečného obalu. |
| validní legacy plaintext dict a záporný násobek 7 mimo generovaný rozsah | Strukturální reader nekontroluje generátorové meze; může přijmout. | Nejde o doporučení takový stav vytvořit. |
| naivní vstup datetime | Považován za UTC před posunem. | Není důkaz správnosti původního času. |
| původní událost s offsetem +120 minut; posunutý den v jiné DST fázi | ISO použije původní +120, ne nové IANA pravidlo posunutého dne. | Přesná pravidlová očekávání, bez kalendářního experimentu. |
| denní souhrn bez časů spánku | Posun pouze date; chybějící pomocné časy zůstanou None. | Žádný vymyšlený čas. |
| mmol=5.0 | sgv=floor(90.091+.5)=90; gb_mmol zůstává 5.0. | Ruční aritmetika, přesné celé sgv; nikoli nový výpočet originální funkce. |
| dva různé ne-long DIA v profilu | Standard diaNone + důvod, původní jednotlivá nastavení zachována. | Nejde o průměrování DIA. |
| override_amount=0 | Outcome changed, protože hodnota není None. | Nula není chybějící hodnota. |
| actual−suggested má absolutní rozdíl přesně 0.05 | Outcome changed; accepted vyžaduje <0.05. | Matematická hranice; konkrétní binaryfloat reprezentaci je nutné při runtime testu specifikovat. |
| food_name má 256 znaků | Výstup str(value)[:255]; poznámka z jiného sloupce se nečte. | Délka názvu není privacy kontrola jeho významu. |
| objekt obsahuje float NaN | JSON serializace odmítne allow_nanFalse. | Není provedený serializer test. |
| souborové jméno obsahuje .. uvnitř | ZIP guard odmítne, i když nejde o cestu. | Jiný guard než outbox basename. |
| datové soubory hotové před manifestem | Manifest zahrne preview+data/meta, sám sebe nikoli. | Popis pořadí sestavení. |
| odvolací archiv | Dva členy revocation.json a manifest.json, bez preview.txt. | Žádný skutečný kód nebo archiv. |
