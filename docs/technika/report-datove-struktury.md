# Hlavní datové struktury reportu

[Technický přehled](README.md) · [Reporty](reporty.md) · [Kvalita a wearable souhrny](report-aktivita-dech-tep.md) · [Reference tříd](../reference/backend/report-wearable-schema.md) · [Výběr CGM](report-cgm-vyber-a-pokryti.md)

Pět tříd v `export_report.py` jsou Pydantic datové modely. Samy metriky nepočítají, neukládají databázové řádky a nepotvrzují, že podklady stačí k jejich zobrazení. Typově přijatelný objekt se může skládat z výchozích nul, neznámých hodnot a neověřených slovníků. Dostupnost a kvalitu musí zachovat producent a čtenář konkrétního údaje.

## ReportCGMData

Všechna pole jsou nepovinná ve smyslu konstrukce modelu: mají default. Výchozí nula není nově naměřená nula. Výpočty časových podílů, GMI, GRI a pokrytí mají samostatné karty.

| Pole | Význam a jednotka | Default |
|---|---|---|
| `avg_glucose`, `sd_glucose` | Průměr a SD glykémie, mmol/L | 0 |
| `cv_percent` | Koeficient variability, % | 0 |
| `gmi_percent` | GMI v procentní škále | 0 |
| `gmi_mmolmol` | GMI v mmol/mol | 0 |
| `tir_percent` | Podíl v cíli pacienta, % | 0 |
| `tbr1_percent`, `tbr2_percent` | Kumulativně pod 3,9 a pod 3,0 mmol/L, % | 0 |
| `tar1_percent`, `tar2_percent` | Kumulativně nad osobním horním cílem a nad 13,9 mmol/L, % | 0 |
| `titr_percent` | Podíl v těsném pásmu 3,9–7,8 mmol/L, % | 0 |
| `below_target_percent` | Podíl pod osobním dolním cílem, % | 0 |
| `tar_std_percent`, `tar_std_l1_percent` | Mezinárodní nad 10,0 a dílčí nad 10,0 do 13,9 mmol/L, % | None |
| `gri`, `gri_zone` | Skóre GRI a jeho datová zóna | 0; „green“ |
| `total_readings` | Počet přijatých CGM bodů | 0 |
| `sensor_active_percent` | Časové pokrytí senzorem, % | 0 |
| `expected_readings_per_day` | Informační očekávaná kadence, bodů/den | 288 |
| `missing_hours`, `missing_days` | Chybějící hodiny a dny podle producenta | 0 |
| `sparse_time_percent` | Podíl času zastoupeného jen řídkými daty, % | None |
| `daily_tir` | Seznam denních slovníků; není zde dále typovaný | [] |

TBR1 zahrnuje TBR2. TAR1 je všechno nad osobní horní mezí, zatímco TAR2 všechno nad 13,9 mmol/L; nejsou to oddělená pásma a jejich vztah závisí na osobní horní mezi. Tyto dvojice se nemají sčítat jako oddělené díly celku. Pro osobní rozdělení se používá `below_target + tir + tar1`. Fixní mezinárodní TAR není totéž co podíl nad libovolně nastaveným horním cílem.

None u mezinárodních nadcílových a řídkých polí znamená nespočteno či starší data, skutečná 0 znamená známý nulový podíl. Ani výchozí `gri_zone='green'` samo nedokazuje příznivý klinický výsledek nad dostatkem dat. Očekávaných 288 je default nosiče, nikoli záruka kadence každého senzoru. [Současná definice pokrytí a chybějících hodin](report-cgm-vyber-a-pokryti.md).

## ReportInsulinData

| Pole | Jednotka a role | Default |
|---|---|---|
| `avg_tdd`, `avg_rapid_daily`, `avg_slow_daily` | U/den; denní celkový/rychlý/bazální průměr | 0 |
| `total_rapid_doses`, `total_slow_doses` | Počty dávek | 0 |
| `daily_tdd` | Seznam denních slovníků | [] |
| `avg_bolus_timing_min` | Časový průměr v minutách; výběr a znaménko určuje producent | None |
| `meals_with_bolus`, `meals_without_bolus` | Počty jídel podle pravidla producenta | 0 |
| `isf_estimates` | Seznam slovníků odhadů; bez vnitřní validace klíčů v této třídě | [] |

Třída neurčuje pravidlo párování jídla s bolusem, jmenovatel TDD ani zdroj ISF. Je nosičem výstupů příslušných producentů. Nelze z deklarace `List[dict]` odvodit správnost každé vnořené hodnoty či jednotky.

## ReportDataQuality

| Pole | Význam | Default |
|---|---|---|
| `period_days` | Dny reportového období | 0 |
| `valid_days` | Počet denních CGM položek; čte jej také souhrnné Wellness | 0 |
| `days_with_data` | Dny s alespoň 70 % časového pokrytí; None je nespočteno | None |
| `completeness_pct` | Procento splněných faktorů kompletnosti, jiná metrika než CGM čas | 0 |
| `cgm_coverage_pct` | Časové pokrytí CGM, % | 0 |
| `has_insulin_data`, `has_slow_insulin` | Dostupnost rychlého inzulinu a bazálu | False |
| `has_meal_data`, `has_iob_data`, `has_garmin_data` | Dostupnost odpovídajících podkladů | False |
| `warnings` | Datová upozornění | [] |
| `degraded_sections` | Zaznamenaná technická selhání nepovinných sekcí | [] |
| `data_from`, `data_to`, `generated_at` | Řetězce časových údajů | prázdný řetězec |

Časy nemají v této třídě datetime validátor. Bool dostupnosti není totéž co obecná přítomnost zařízení. `valid_days` a `days_with_data` mají různé definice a nelze je zaměnit. Prázdná datová či technická upozornění nejsou samostatným potvrzením všech měření. [Wellness a oba počty dnů](report-wellness.md).

## ReportDataResponse

Povinné jsou `period_days`, řetězce `period_from/period_to/generated_at` a tři vnořené modely `cgm`, `insulin`, `quality`. Z odpovídajících slovníků je Pydantic může zkonstruovat. `patient_name` má default „Pacient“, `advanced` prázdný slovník.

Advanced je rozšiřitelný obal bez podrobného schema klíčů; jednotlivé korelace, epizody, zdroje a další podklady potřebují vlastní kontrakt. Třída nepotvrzuje čerstvost, časovou zónu, půlotevřenost období ani klinickou správnost vnořeného slovníku. [Skládání reportu](report-skladani.md).

## AGPDataPoint

Všech šest polí je povinných: float `hour_minute` a float `p5/p25/p50/p75/p95`. Čas je **desetinná hodina** místního slotu, například 6.25 = 06:15. Percentily jsou glykémie v mmol/L. Model sám nekontroluje časový rozsah, vzájemné pořadí percentilů ani minimum dnů.

API používá číselné body a nedostatečné sloty vynechává. Reportová varianta AGP naopak může v obyčejných slovnících zachovat percentily None jako mezeru grafu; tyto prázdné body nepřevádí do `AGPDataPoint`, protože povinný float None odmítá. To jsou dva různé výstupní kontrakty stejného výpočetního podkladu.

## Co ověřuje samotný Pydantic model

Třídy nemají vlastní validátory rozsahů ani strict konfiguraci. Ověření s dostupným Pydantic 2.14.0 potvrdilo běžnou konverzi řetězce „14“ na počet dnů 14, ignorování neznámého pole a přijetí TIR 150 bez dodatečné klinické mezní kontroly. Chybějící povinné části či None v povinném AGP float vyvolají `ValidationError`.

Seznamové a slovníkové defaulty jsou mezi instancemi oddělené. Zápis do jedné instance proto v ověřeném prostředí nezměnil jinou instanci. Žádná z těchto tříd neprovádí síťové či databázové IO, commit nebo vlastní cache. Tyto vlastnosti modelů nejsou důkazem správnosti každé metriky nebo celé odpovědi. [Skutečný rozsah 58 společných případů](../vyvoj/overeni-dokumentace.md#overeni-report-wearable-schema-20261023).
