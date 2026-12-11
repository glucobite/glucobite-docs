# Reference souhrnného a denního Wellness

[Reference](../README.md) · [Modulový kontext](../../technika/report-wellness.md) · [Výpočtové karty](../../medicina/wellness.md)

Pět původních definic: minimum dnů, souhrnné skóre, dva vnitřní helpery a denní producent. Rozdíly vah, vstupů a dostupnosti jsou výslovné; původní CGM a knihovní závislosti zůstávají dřívějšími kartami.

## Modul `backend/routers/export_report.py`

<a id="symbol-95502e008aa2727d"></a>
### `wellness_min_measured_days`

**ID:** `SYMBOL-95502e008aa2727d` · **Umístění:** `backend/routers/export_report.py:2923`

```python
wellness_min_measured_days(period_days: int) -> int
```

Určí minimální počet změřených dnů pro vydání souhrnného Wellness skóre podle délky reportu. Hlavní skórovací helper jej volá při předaném procentu pokrytí.

**Vstupy, výsledek, účinky a meze:** Vstup period_days je počet kalendářních dnů reportu; výstup je celé max(1,ceil(0,7×period_days−1e−9)). Pro 7/14/30/90 dnů vrací 5/10/21/63. Malý odečet chrání celočíselnou hranici proti plovoucí aritmetice. Nemění data, nečte DB a sám nevaliduje rozsah či typ; nula a záporné počty skončí na minimu 1, nevhodný typ může vyvolat TypeError. Nejde o pevné minimum pěti dnů pro všechna období.

**Souvislosti:** [Datový průchod obou skóre](../../technika/report-wellness.md), [CALC karty](../../medicina/wellness.md), [CGM výběr](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wellness-20261023).

<a id="symbol-b4f8285d8f46952b"></a>
### `_calc_gbite_wellness`

**ID:** `SYMBOL-b4f8285d8f46952b` · **Umístění:** `backend/routers/export_report.py:2928`

```python
_calc_gbite_wellness(*, tir: float, period_days: int, hypo_events: list, oura_readiness: float | None, oura_sleep_score: float | None, oura_hrv_trend: str | None, cgm_readings: int | None=None, oura_state: str | None=None, measured_days: int | None=None, coverage_pct: float | None=None) -> dict
```

Složí souhrnné experimentální Wellness skóre za období z CGM a dostupných Oura složek, včetně sestavy zdrojů, chybějících údajů a brány pokrytí. Hlavní reportový builder výsledek uloží do advanced.gbite_wellness.

**Vstupy, výsledek, účinky a meze:** Všechny vstupy jsou keyword-only: tir je mezinárodní TIR v procentech (3,9–10,0mmol/L), period_days počet dnů, hypo_events seznam začátků epizod, readiness/sleep body 0–100 čiNone, HRV trend slovní kategorie, cgm_readings počet přijatých CGM bodů, oura_state stav zdroje, measured_days počet položek cgm.daily_tir, coverage_pct procento časového pokrytí. Bez CGM při počtu≤0 vrací okamžitě score 0/unavailable/no_cgm s omezeným tvarem metadat; None zachovává kompatibilitu bez této početní brány. Pro TIR bere min(tir/70,1), při známé 0 bere 0, přiNone zůstává starý norm 0,5. Bez hypo je max(0,measured_days−počet různých start_date_local, jinak prvních 10znaků start)/measured_days; measured_daysNone použije period_days, measured_days≤0 složku vynechá. Počítá pouze datum začátku, nepřidává každý den přesahu epizody. Readiness a sleep dělí 100; HRV stoupající/stabilní/klesající mapuje 1/0,8/0,4, jiné hodnoty vynechá. Váhy 30/20/20/15/15 se přeškálují podle dostupných složek: round(100×součet norm×váha/součet dostupných vah), finálně omezí 0–100. Pruhové contribution zůstávají nezaškálovaným zaokrouhlením norm×původníváha. _status rozlišuje included/missing_data/not_collected/unknown; sestava nemusí mít všech 5složek. Přehled zdrojů je metadata, ne filtr: nenulová i nulová dodaná hodnota má přednost před stavem not_used; přímý nesourodý vstup neodmítne. TIRNone fallback není běžný hlavní vstup, který předává známý TIR. Až po výpočtu, pokud coverage_pct neníNone, zamítne rawpokrytí<70 nebo předaný measured_days<wellness_min_measured_days. Vrátí score0/unavailable/low_coverage, vysvětlující coverage a partialTrue, ale ponechá již spočtené components/computed_from; jejich příspěvky nejsou vydaný výsledek. coverageNone vypne obě závěrečné brány; measured_daysNone vypne samotnou bránu počtu dnů. Funkce vstupy nemění, nic neukládá, nevaliduje schema/rozsahy a typové chyby se šíří i před pozdní bránou. interpretation stále generuje historický verdikt, aktuální HTML jej nečte a používá neutrální zobrazení. Platná nula nemá příznak unavailable, ale současná podmínka rendereru score>0 její box skryje. Podrobnosti obou skóre, metadat a reprodukcí uvádí modulový kontext.

**Souvislosti:** [Datový průchod obou skóre](../../technika/report-wellness.md), [CALC karty](../../medicina/wellness.md), [CGM výběr](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wellness-20261023).

<a id="symbol-3d33b05fef63a27e"></a>
### `_calc_gbite_wellness._status`

**ID:** `SYMBOL-3d33b05fef63a27e` · **Umístění:** `backend/routers/export_report.py:3187`

```python
_status(key: str, value) -> str
```

Přiřadí jedné složce stav vůči sestavě zdrojů, aby report rozlišil chybějící data od zdroje, který člověk nepoužívá. Je to vnitřní čistý helper jednoho výpočtu.

**Vstupy, výsledek, účinky a meze:** Vstupy key a value označují identitu složky a již normalizovanou hodnotu; closure obsahuje trojici Oura klíčů a _oura_in_setup. Jakákoli hodnota jiná nežNone včetně 0 vrací included. Chybějící CGM složka vrací missing_data, chybějící Oura při sestavěTrue missing_data, přiFalse not_collected, jinak unknown. Neověřuje interval hodnot ani konzistenci stavu s dodanou hodnotou. Volá jej dictionary comprehension v rodiči pro všech 5 složek; nic neukládá a nemá samostatný veřejný životní cyklus.

**Souvislosti:** [Datový průchod obou skóre](../../technika/report-wellness.md), [CALC karty](../../medicina/wellness.md), [CGM výběr](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wellness-20261023).

<a id="symbol-35f7bffff70756e4"></a>
### `_calc_gbite_wellness._contrib`

**ID:** `SYMBOL-35f7bffff70756e4` · **Umístění:** `backend/routers/export_report.py:3226`

```python
_contrib(norm: float | None, weight: int) -> int | None
```

Převede normalizovanou složku na původní bodový příspěvek pro rozpis pruhů. Tento údaj sám není přeškálované konečné skóre.

**Vstupy, výsledek, účinky a meze:** Vstupy norm (bezrozměrná hodnota, běžně 0–1, neboNone) a weight (původní maximum bodů) dávají round(norm×weight), přiNone vrátíNone. Známá 0 se zachová jako 0, nepoužívá falsy test. Pythonround má zaokrouhlení půlek k sudému číslu. Volá jej rodič při konstrukci každé komponenty; bez DB či změny vstupů. Neukládá stav, nedělá vlastní clamp ani validaci; při nevhodném typu se chyba šíří.

**Souvislosti:** [Datový průchod obou skóre](../../technika/report-wellness.md), [CALC karty](../../medicina/wellness.md), [CGM výběr](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wellness-20261023).

<a id="symbol-8f086452b2f7e1e2"></a>
### `calc_wellness_scores`

**ID:** `SYMBOL-8f086452b2f7e1e2` · **Umístění:** `backend/routers/export_report.py:3316`

```python
calc_wellness_scores(user_id: int, db, period_from: datetime, period_to: datetime) -> list
```

Načte za období CGM a Garmin podklady a vytvoří samostatné denní skóre, dostupnost a příznaky označených dnů. Hlavní report z tohoto seznamu dále vytváří graf, souhrny a skupiny pro průzkumné porovnání inzulinu.

**Vstupy, výsledek, účinky a meze:** Async vstupy jsou user_id, databázová session a aware hranice období; návrat je chronologický seznam objektů po místních dnech zóny reportu. Začátek zaokrouhlí dolů na místní půlnoc, konec zachová. Dvě rangequery omezí účet a interval[cur,end), CGM navíc dynamickým CGM_SENSOR_ONLY (zdroj/kvalita/arbitráž kontextu). Garmin data se zde neověřují přes registr zdrojů. Načtené řádky seskupí vRAM podle to_local(timestamp).date(); den bezCGM vynechá úplně. Denní TIR a TBR<3,9mmol/L počítá bodově přes gs.glucose_band_percentages bez R5vah. Body: min(40,TIR/70×40),max(0,30−TBR×7,5),BBmin(20,mean/100×20),stresmax(0,10−mean/10). Každá Garmin složka bez hodnoty se vynechá; skutečná 0 se zahrne. Skóre round(100×součetbodů/max_points), max_points70/80/90/100; na rozdíl od souhrnného helperu nemá závěrečný clamp. Dostupnost rozhoduje _calculate_cgm_coverage(časy,1,window=(cur,nxt)) s již zaokrouhleným procentem≥70; pod hranicí scoreNone/unavailable/low_coverage. Předává však místní datetime hranice téže zóny bez převodu doUTC: jejich rozdíl je 24hodin i naDST, takže plný jarní 23hden má 95,8% a podzimní 25hden strop 100%; není to stejná brána jako _dny_s_daty. U částečného posledního dne používá rovněž celý půlnoc–půlnoc jmenovatel. Vyhodnocený den označí red při TIR<50 nebo TBR>5 nebo dostupném průměruBB<25; stres či score<60 nejsou samostatné redpodmínky. Nevyhodnocený den označí jen při alespoňjednom bodu<3,0mmol/L; nejde o detekci potvrzenéL2epizody. Adekvátně pokrytý den může obsahovat takový bod a přesto nebýt red, pokud ostatní podmínky neplatí. Výstup nese date,score,tir_pct,is_red_flag/red_flag_reason,max_points,has_wearable,coverage_pct,unavailable/unavailable_reason,severe_hypo_in_data. Typred je bool. DB/schéma/výpočtové chyby funkce nechytá, necommituje a nic nezapisuje; nemá vlastní cache ani souběžné dávky. RAM SQLite ověření použilo pouze UTCfixture a explicitní obnovení timezone a atributový nosič; neověřuje PostgreSQLdriver/session. Souhrnné skóre není průměr těchto denních skóre.

**Souvislosti:** [Datový průchod obou skóre](../../technika/report-wellness.md), [CALC karty](../../medicina/wellness.md), [CGM výběr](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-wellness-20261023).

