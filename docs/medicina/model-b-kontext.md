# Model B: volitelný kontext hodinek, spánku a připravenosti

[Model B](model-b-kontrakt.md) · [Datové vstupy](../vyvoj/model-b-data.md) · [Reference kontextu](../reference/backend/model-b-kontext.md)

ID: `CALC-MODEL-B-CONTEXT`. Implementace: `backend/services/model_b_context.py`, podle [snímku V1](../zmeny/vydani.md). Modul sestavuje výzkumný snímek 19 příznaků k okamžiku dávky. Kontext je volitelný: chybějící zařízení, metrika nebo celý export vytváří chybějící hodnotu, nikoli samo o sobě odmítnutí základní epizody B. Výzkumné použití neznamená, že hodinky upravují nynější dávkové doporučení v aplikaci.

## Tři údaje o každém výsledku

`ContextSnapshot` obsahuje hodnoty, mapu dostupnosti a původ. Chybějící hodnota je NaN s příznakem False, nikoli nula. Původ uvádí poskytovatele, čas pozorování a dostupnosti, případně skutečného nahrání a základ rekonstrukce. `model_vector()` vrací pouze 19 čísel v pevném pořadí, dostupnostní mapu k nim automaticky nepřipojuje.

Běžný výběr požaduje správného člověka, fyzický čas nejpozději při rozhodnutí a available_at nejpozději při rozhodnutí. **Význam available_at závisí na adaptéru.** Pro některá data je to skutečný created_at, pro jiná jen fyzický čas nebo rekonstruovaný konec spánku. Samotný úspěch tohoto filtru proto neprokazuje, že všechna použitá data byla tehdy dostupná online.

## Volitelné soubory a původ času

| CSV | Požadované sloupce a použití |
|---|---|
| `model_b_garmin_realtime_readings.csv` | timestamp, created_at, heart_rate, stress, body_battery, steps, source. Poskytovatel se sjednotí na garmin; dostupnost = created_at. |
| `model_b_oura_heartrate.csv` | timestamp, bpm, source. Poskytovatel je oura; awake/sleep se nepoužije k rozdělení poskytovatele. Dostupnost = timestamp, samostatný ingest není v tomto vstupu doložen. |
| `model_b_health_connect_hr_readings.csv` | timestamp, created_at, heart_rate, source. Poskytovatel je health_connect; dostupnost = created_at. |
| `model_b_garmin_ciq_samples.csv` | timestamp, created_at, metric, value; jeden řádek je jedna metrika. Dostupnost = created_at, poskytovatel garmin. |
| `model_b_oura_daily_sleep.csv` | date, bedtime_end, created_at, score, total_sleep_seconds, average_hrv. Dostupnost se rekonstruuje na bedtime_end; created_at se zachová samostatně. Bez bedtime_end se řádek přeskočí. |
| `model_b_oura_daily_readiness.csv` | date, created_at, score, hrv_balance. Při shodném datu spánku je dostupnost nejpozdější bedtime_end tohoto dne; bez spánku se použije skutečný created_at. |

Přítomný soubor s chybějícími požadovanými sloupci nebo neplatným povinným časem vyvolá chybu. Tolerance chybějícího kontextu tedy neznamená tiché přijetí poškozeného souboru. CSV je UTF-8 s BOM, čísla mohou mít desetinnou čárku; nečíselná a nekonečná hodnota se z mapy metrik vynechá. Fyziologické meze jako tep >0 nebo SpO₂ ≤100 tento parser samostatně nevynucuje.

## Zamezení dvojímu započtení CIQ

CIQ řádky heart_rate, body_battery, stress a steps loader přeskočí, protože se zrcadlí do realtime exportu. Počet přeskočených řádků je součástí diagnostiky. Z CIQ přijme respiration, spo2, calories, floors, active_minutes, distance a resting_heart_rate. Neznámé metriky přeskočí a spočte zvlášť.

Do nynějšího 19členného vektoru se z těchto výhradních CIQ metrik promítají **respiration a spo2**. Zbývající přijaté metriky mohou být ve vstupním balíku, ale nemají zde vlastní příznak. Nepřítomnost takového příznaku není důkaz, že zařízení údaj neposkytlo. Identita instalace hodinek se nepoužije jako nový fyziologický poskytovatel.

## Přesných 19 příznaků

Všechny níže uvedené časové hrany jsou včetně. „Poslední“ se vybírá maximem dvojice timestamp a textový název zdroje; při stejném čase tak rozhoduje lexikografické pořadí, nikoli uživatelské nastavení priority zdrojů.

| Pořadí a identifikátor | Výpočet a jednotka |
|---|---|
| 1 `heart_rate_last_bpm` | Poslední tep z minulých 60 min, bpm. |
| 2 `heart_rate_mean_30m_bpm` | Prostý průměr bodů za 30 min od poskytovatele vybraného posledním tepem. |
| 3 `heart_rate_trend_60m_bpm_per_min` | OLS sklon za 60 min od téhož poskytovatele, bpm/min. |
| 4 `stress_last` | Poslední skóre stresu za 60 min. |
| 5 `stress_mean_30m` | Bodový průměr stresu za 30 min od vybraného poskytovatele. |
| 6 `stress_trend_60m_per_min` | OLS sklon stresu za 60 min, body skóre/min. |
| 7 `body_battery_last` | Poslední Body Battery za 60 min. |
| 8 `body_battery_trend_60m_per_min` | OLS sklon Body Battery za 60 min, body skóre/min. |
| 9 `steps_rate_30m_per_min` | Rozdíl posledního a prvního kumulativního počítadla za 30 min / jejich časový rozdíl v minutách. |
| 10 `sleep_score_previous_night` | Skóre z nejpozději dokončeného dostupného spánku za posledních 36 h. |
| 11 `sleep_duration_previous_night_hours` | Sekundy z téhož spánku / 3 600, v hodinách. |
| 12 `hrv_previous_night_ms` | HRV z téhož spánkového záznamu, ms. |
| 13 `readiness_score` | Skóre z nejnovějšího dostupného místního data: dnešek nebo včerejšek. |
| 14 `readiness_hrv_balance` | HRV balance ze stejného readiness záznamu. |
| 15 `respiration_last_brpm` | Poslední dechová frekvence za 60 min, dechy/min. |
| 16 `respiration_mean_30m_brpm` | Bodový průměr dechové frekvence za 30 min od vybraného poskytovatele. |
| 17 `respiration_trend_60m_per_min` | OLS změna dechové frekvence za minutu, tedy (dechy/min)/min. |
| 18 `spo2_last_pct` | Poslední saturace za 12 h, v procentech. |
| 19 `spo2_min_12h_pct` | Nejnižší dostupná saturace za 12 h; při shodě dřívější čas. |

Tep, stres, Body Battery a respirace používají pro jednu metriku jednoho poskytovatele. Každá metrika může vybrat jiného. Průměr není časově vážený, body nejsou tímto helperem deduplikovány a OLS nevyžaduje minimální délku historie ani limit vnitřní mezery. Potřebuje nejméně dva body a kladný rozptyl časů. Dva různé body blízko sebe tak mohou vytvořit dostupný trend.

OLS používá x v minutách a vrací `Σ(x−průměr(x))(y−průměr(y)) / Σ(x−průměr(x))²`. Chybějící průměr za 30 min může existovat současně s dostupnou poslední hodnotou za 60 min. Například jediný tep před 45 min dává poslední tep, ale žádný 30minutový průměr ani sklon.

Kroky vybírají první a poslední bod ze všech dostupných položek s metrikou steps, bez samostatného omezení na jediný zdroj. Rozdíl musí být nezáporný a časový odstup kladný; reset počítadla vede na chybějící hodnotu. V nynějším standardním loaderu přicházejí kroky z realtime Garminu, ale samotný helper nezaručuje izolaci zdrojů, pokud jiný volající sestaví balík ručně.

SpO₂ používá širší 12hodinové okno oddělené od realtime hodiny. Minimum se vybírá ze **všech** dostupných poskytovatelů v tomto okně; poslední a minimum proto mohou mít jiný původ. Jde o výzkumnou konstrukci příznaku. Klinické tvrzení, že konkrétní minimum z hodinek dokládá desaturaci nebo předpovídá následnou glykémii, tímto kódem doloženo není.

## Spánek a readiness nejsou jednodenní online snapshot

Z dostupných spánků v posledních 36 hodinách se vybere nejpozdější konec, při shodě název zdroje. Z něj se vezmou všechny tři spánkové metriky. Pokud nejnovější záznam nemá HRV, starší dostupné HRV se nedoplňuje. Název previous_night tak nemusí znamenat přesně předchozí kalendářní noc.

Readiness vybírá dnešek nebo včerejšek podle `timezone_name` předaného do `context_at`, nejpozdější datum a zdroj. Jde o rozdíl kalendářních dat, ne pevné stáří 24 hodin. Budoucí místní datum je vyloučeno, stejně jako dostupnost po okamžiku rozhodnutí.

Oura spánek nahraný později může být ve výzkumném snímku přítomen již od fyzického konce spánku. Totéž platí pro readiness spárovanou podle dne. Záznam proto nese `availability_basis` a skutečný `ingested_at`; tato rekonstrukce není zaměnitelná s online kontrolou created_at. Inventura počítá duplicitní dny, chybějící HRV, shody readiness se spánkem a případy nahrání více než 36 hodin po rekonstruovaném konci.

## Referenční příklady a omezení původu

Tep 60 bpm v t−30 min a 90 bpm v t dává průměr 75 bpm a sklon 1 bpm/min. Bod se skutečným časem před dávkou, ale created_at až po ní, realtime větev nepoužije. Novější tep z jiného poskytovatele může přepnout celou tepovou historii na tohoto poskytovatele a způsobit nedostupný trend.

SpO₂ 90 % přesně v t−12 h a 98 % před hodinou dává poslední 98 % a minimum 90 %. Bod starší o další minutu se vynechá. Jde o umělý výpočtový příklad, nikoli zdravotní interpretaci konkrétní saturace.

Původ průměru a trendu ukládá metadata posledního vybraného bodu; neobsahuje seznam všech přispívajících vzorků ani samostatný otisk celé agregace. `available` vyjadřuje, že předaná hodnota není None. U ručně sestaveného balíku s NaN by tak mohl být příznak True; standardní CSV parser nečíselné hodnoty předem odstraňuje.

Společné ověření adaptérů a kontextu zahrnuje 100 skutečně spuštěných syntetických kontrol. Zkoušeny byly všechny podporované typy CSV, chybějící soubor/sloupec, opožděné nahrání, 30/60minutové i 12/36hodinové hrany a kalendářní stáří readiness. Žádná skutečná osobní ani kohortní data nebyla při dokumentování otevřena. [Reference 28 symbolů](../reference/backend/model-b-kontext.md) propojuje pravidla s konkrétními funkcemi a callbacky.

[M1 experiment](../vyvoj/model-b-m1.md) používá 19 hodnot kontextu pro dva různé observační úkoly. Kapitola vysvětluje chybějící kontext veřejných dat, trénovací imputaci i význam příznaku časového odstupu.
