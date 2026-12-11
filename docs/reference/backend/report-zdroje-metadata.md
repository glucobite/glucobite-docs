# Reference zdrojů, segmentů CGM a zobrazených dnů reportu

[Reference](../README.md) · [Zdroje a počty](../../technika/report-zdroje-a-provenience.md)

Sedm definic rozlišuje zobrazované zdroje, počet událostí a ekvivalent dnů, uzavřené popisné období a původní analytické stavy. Přehled není jednotnou kontrolou platného měření každé metriky.

## Modul `backend/routers/export_report.py`

<a id="symbol-a7ef85848e22dbc9"></a>
### `_cgm_source_label`

**ID:** `SYMBOL-a7ef85848e22dbc9` · **Umístění:** `backend/routers/export_report.py:7535`

```python
_cgm_source_label(source: str | None) -> str
```

Převede interní zdroj CGM na společný lidský název pro souhrn i segmenty.

**Vstupy, výsledek, účinky a meze:** Vstup source string nebo None; prázdný či chybějící vstup použije legacy libre. Prefix dexcom vrací Dexcom, prefix libre FreeStyle Libre 2+, prefix syai (`syai_app` i `syai`) Syai Tag (SYAI-1, 27. 10. 2026), ostatní řetězce vrací přímo. Prefixy rozlišují velikost písmen. Název není ověřením skutečného modelu senzoru ani dostupnosti spojení. Čistá funkce bez IO, mutace, cache či retry; nestringový truthy vstup může propagovat AttributeError. Používají ji payload segmentů a builder metadat. Původní tělo se vykonalo v 74 společných syntetických kontrolách, nejde o připojení ke skutečnému senzoru.

**Souvislosti:** [Definice, příklady a doložená omezení](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-zdroje-metadata-20261023).

<a id="symbol-0103f62913867ced"></a>
### `_cgm_segments_payload`

**ID:** `SYMBOL-0103f62913867ced` · **Umístění:** `backend/routers/export_report.py:7549`

```python
_cgm_segments_payload(segments: list | None, period_from: datetime | None, period_to: datetime | None) -> list
```

Připraví zobrazitelný seznam časových úseků vlastnictví CGM oříznutých na reportové období.

**Vstupy, výsledek, účinky a meze:** Vstupy seznam segmentů start/end/source/points a volitelné expected_per_day, oba datetime kraje období. Bez seznamu či některé hranice vrací []. V reportové zóně ořízne polootevřené úseky; None kraj znamená neomezený. Nepozitivní průnik vynechá. From je datum počátku, to datum konce minus jednu sekundu, days rozdíl kalendářních dat plus jedna. Points pouze kopíruje, po ořezu je nepřepočítá. Kadence v minutách je round(1440/expected_per_day,1), při chybějícím či nulovém jmenovateli None. Neprovádí nové rozhodování o primárním senzoru. Libovolná chyba uvnitř sestavení zahodí celý výstup a zaloguje ji, nikoli jen chybný úsek. Bez DB či mutace vstupů; logging je jediný účinek. Původní tělo, zóna Praha a úzká tabulka byly ověřeny v 74 společných případech; sub-sekundové či neplatné přímé vstupy nejsou zárukou obecných kalendářních intervalů.

**Souvislosti:** [Definice, příklady a doložená omezení](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-zdroje-metadata-20261023).

<a id="symbol-ca617c0124988a9c"></a>
### `_r19_uzavrene_dny_z_daily`

**ID:** `SYMBOL-ca617c0124988a9c` · **Umístění:** `backend/routers/export_report.py:7594`

```python
_r19_uzavrene_dny_z_daily(daily, today_date, vychozi: int) -> int
```

Pro zobrazení omezí dosavadní počet na položky denního seznamu před dnešním datem, aniž by přepočítal analytický vzorek.

**Vstupy, výsledek, účinky a meze:** Vstupy daily, today_date a výchozí počet. Jen skutečný list je čitelný; každý item poskytuje date přes get, převede se str(date)[:10] a date.fromisoformat. Počítají se položky s datum<today_date, nikoli unikátní data; výsledek min(počet,int(vychozi or 0)). Prázdný čitelný list znamená známou 0, ne fallback. Ne-list nebo jediná položka s AttributeError/TypeError/ValueError vrací celý dosavadní počet, nikoli částečný součet. Nekontroluje spodní mez období ani duplicity, obojí musí garantovat producent. Vadný default či neporovnatelné today_date mohou dál propagovat chyby. Bez IO, mutace a retry. Main touto funkcí upravuje jen zobrazené Oura dny, ne advanced.oura.days či výpočty korelací. Vazba CALC-REPORT-SOURCE-DISPLAY, původní tělo v74 společných kontrolách, ne skutečný obsah Oura účtu.

**Souvislosti:** [Definice, příklady a doložená omezení](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-zdroje-metadata-20261023).

<a id="symbol-cf4aaeef52d4c832"></a>
### `_r19_uzavrene_dny_zdroju`

**ID:** `SYMBOL-cf4aaeef52d4c832` · **Umístění:** `backend/routers/export_report.py:7614`

```python
_r19_uzavrene_dny_zdroju(db, user_id: int, period_from: datetime, period_to: datetime, overview: dict | None, tz_name: str) -> None
```

Doplní days_closed_r19 a obnoví popisnou souhrnnou větu wearables; původní days/state ponechá pro analýzu.

**Vstupy, výsledek, účinky a meze:** Async db/user_id/period_from/period_to/overview/tz_name. Prázdný přehled přeskočí. Pro každý známý nevynechaný zdroj volá registrovaný count_data_days s horní mezí period_to−1 mikrosekunda a použije min(dosavadní dny,int(výsledek or 0)). Neznámý či excluded_by_patient zdroj nechá dosavadní počet. Mutuje přehled doplněním days_closed_r19 a summary; původní days/state nemění, souhrn skládá původním summary_sentence z kopií s uzavřeným počtem. Chybu counteru zaloguje, zachová dosavadní počet a pokusí se o rollback; i chybu rollbacku zvlášť zachytí a loguje. Lookup spec_for a závěrečné skládání summary leží mimo tento catch a mohou chybu propagovat; nejde o absolutní záruku neselhání. Žádný vlastní retry či kompenzace minulých zdrojů. V74 kontrolách se vykonalo původní tělo/lookup/summary s přesnými registrovými názvy, ale count i rollback byly výslovné paměťové náhrady. Neprovedla se skutečná transakce ani DB denní definice zdrojů. Viz CALC-REPORT-SOURCE-DISPLAY a dřívější rozlišení analytického období FIND-D3-41.

**Souvislosti:** [Definice, příklady a doložená omezení](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-zdroje-metadata-20261023).

<a id="symbol-567b436e5747be35"></a>
### `_build_data_sources_used`

**ID:** `SYMBOL-567b436e5747be35` · **Umístění:** `backend/routers/export_report.py:7660`

```python
_build_data_sources_used(*, has_garmin: bool, oura_avail: bool, oura_days: int, hr_days: int, stress_days: int, steps_days: int, sleep_nights: int, bp_count: int, has_insulin: bool, cgm_pct: float, meal_cnt: int, period_days: int, cgm_source: str | None=None, cgm_segments: list | None=None, period_from: datetime | None=None, period_to: datetime | None=None, sleep_source: str='health_connect', steps_source: str | None=None, wearable_overview: dict | None=None) -> dict
```

Sestaví dvanáct metadatových řádků pro tabulku zdrojů reportu; různé řádky používají různé definice počtu a dostupnosti.

**Vstupy, výsledek, účinky a meze:** Keyword vstupy jsou počty dnů/nocí/událostí, přítomnost Garmin/Oura/rychlého inzulinu, pokrytí CGM v procentech, period_days, vybrané sleep/steps zdroje, CGM segmenty a wearable overview. Vrací nový dict dvanácti řádků přes nested _entry. CGM days=round(period_days*cgm_pct/100) při kladné délce, dostupnost cgm_pct>0; jde o ekvivalent plných dnů, ne unikátní data. Multi_source znamená více segmentů, řetězec názvů potlačuje jen sousední stejné názvy. Kroky mapují legacy názvy tabulek, default Garmin; neznámé ID se zachová s fallback názvem Garmin CIQ. Spánek vždy přidává / sloučeno, neprokazuje počet přispívajících zařízení. Inzulin má statický NovoPen6NFC a celé period_days při libovolném has_insulin; hlavní call používá přítomnost rapid dávek. Jídla a tlak jsou počty x. Tep zde popisuje pouze HC, stres Garmin. BodyBattery přebírá stress_days, Oura HRV/teplota/SpO2 stejný oura_days, nikoli samostatné počty platných měření. Dostupnost wearables je třístavová přes registry, kladný počet má přednost; bez overview zachovává dvoustavovou kompatibilitu. Čisté sestavení s importy čistých registrů, bez vlastních DB dotazů, přepočtu resolveru či vstupní validace; chyby typů/registrů mohou propagovat chybu. Vazba CALC-REPORT-SOURCE-DISPLAY; FIND-D3-672 dokládá stresový proxy počet v BB řádku. Sedm původních definic, původní priority/statusy, úzký main call a řádkový renderer ověřeny v74 syntetických kontrolách, nikoli celý builder či živá data.

**Souvislosti:** [Definice, příklady a doložená omezení](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-zdroje-metadata-20261023).

<a id="symbol-d0dde5f94f8eede1"></a>
### `_build_data_sources_used._entry`

**ID:** `SYMBOL-d0dde5f94f8eede1` · **Umístění:** `backend/routers/export_report.py:7705`

```python
_entry(source: str, label: str, days: int, avail: bool | None, *, unit: str='d') -> dict
```

Zabalí zdroj, lidský název, počet, dostupnost a jednotku do jednotného řádku tabulky.

**Vstupy, výsledek, účinky a meze:** Vstupy source/label/days/avail a keyword unit s defaultem d. Vrací nový slovník source/source_label/days/available/unit beze změny hodnot. Parametr days je jen společné historické jméno; může nést noci nebo počet událostí. Avail může být True/False/None, nevynucuje bool a sám nic nepočítá ani nevaliduje. Bez IO/mutace/cache/retry; chybné kombinace neodhaluje. Používá outer pro všech dvanáct řádků, skutečný renderer pak None skryje a dostupné řádky formátuje podle unit. Callback vykonán přes původní outer v74 společných případech; žádné samostatné klinické pravidlo.

**Souvislosti:** [Definice, příklady a doložená omezení](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-zdroje-metadata-20261023).

<a id="symbol-0204dbd8cba6017f"></a>
### `_build_data_sources_used._wear_avail`

**ID:** `SYMBOL-0204dbd8cba6017f` · **Umístění:** `backend/routers/export_report.py:7708`

```python
_wear_avail(days: int, metric: str) -> bool | None
```

Převede počet a typ metriky na třístavovou dostupnost přes společný registr priorit a přehled zdrojů.

**Vstupy, výsledek, účinky a meze:** Vstup days a klíč metric; čte uzavřené wearable_overview. Předá původnímu row_availability pořadí default_priority(metric). Kladný days vrací True ještě před čtením přehledu. Pro nulový počet bez přehledu False; s přehledem False, je-li některý podporovaný zdroj used nebo connected_no_data, jinak None. Tato funkce sama neměří platnost konkrétní metriky, kvalitu ani živé spojení. Zdrojové priority neurčuje znovu a nečte uživatelská nastavení resolveru. Bez IO, mutace, cache/retry; chyby registru mohou propagovat chybu. Původní nested funkce a skutečné priority/row_availability se vykonaly v74 společných kontrolách, modelové symboly byly jen neprůhledné nosiče bez importu modelů či DB.

**Souvislosti:** [Definice, příklady a doložená omezení](../../technika/report-zdroje-a-provenience.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-zdroje-metadata-20261023).

