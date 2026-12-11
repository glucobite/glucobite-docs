# Reference serveru: řada a delta pro Garmin ciferník

[Výklad](../../technika/garmin-cifernik-server.md) · [Související přenos](garmin-ciq-prenos.md) · [API](../../api/operace/garmin_ciq.md) · [Index](../README.md)

Pět nových definic routeru doplňuje současný router na 61 položek. Dříve vložený řadicí callback uvnitř trendu je přesunutý do společného helperu; aktivní index používá nový symbol a připnutou pojmenovanou událost. Tři změněné původní definice mají aktualizované karty v referenci přenosu. Součástí této stránky je také 22 samostatně přezkoumaných definic nového testového modulu.

## Běhové definice a datový model

64 nových případů ve třech výsledcích obsahuje 59 kontrol původních modelů/helperů/celého builderu, čtyři původního repo SQL a jeden složení query se sérií. Původní pytest suite se do těchto počtů nezapočítává.

<a id="symbol-59a1908a97dd3547"></a>
### `CurrentSeries`

**ID:** `SYMBOL-59a1908a97dd3547` · **Umístění:** `backend/routers/garmin_ciq.py:1389`

```python
CurrentSeries(BaseModel)
```

Nese zobrazovací řadu jednoho zdroje v jednotce hlavní glykémie.

**Vstupy, výsledek, účinky a meze:** Pydantic model vyžaduje start (Unix sekundy), step_s (sekundy kroku) a values (List float/null). Bod i přísluší oknu start+i×step_s; null je chybějící dotázaný bod, nikoli nula. Samotné deklarace nevynucují délku 36, krok 300 nebo kladnost start/kroku; tyto hodnoty nastavuje _series_for_watch. Model byl konstruován a jeho schéma generováno skutečným Pydantic 2.6.3. Není to validace klinického měření ani hotový ciferník.

**Druh důkazu:** Původní vybrané tělo/model ve vykonaných případech; vnější služby a celé prostředí mají uvedené náhrady.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-c26b27b520160706"></a>
### `_points_of_source`

**ID:** `SYMBOL-c26b27b520160706` · **Umístění:** `backend/routers/garmin_ciq.py:2576`

```python
_points_of_source(readings, source_id: str) -> list[tuple[datetime, float]]
```

Vybere a časově seřadí číselné body požadovaného zdroje pro trend, deltu a graf.

**Vstupy, výsledek, účinky a meze:** Přijímá iterable čtení a source_id. Přes dodaný cgm_source_priority.source_id_for_reading ponechá stejný zdroj, jen datetime timestamp, naivní čas označí UTC a hodnotu převádí float. TypeError/ValueError převodu přeskočí; jiné chyby atributů se mohou propagovat. Aware čas již nepřevádí na jiný offset, ale Python porovnává jeho okamžik. Stabilní sort podle prvního prvku zachová pořadí shodných časů; neodstraňuje duplicity, NaN nebo kalibrace. V běžném průchodu filtry účtu/smazání/kalibrace/manual/future provádí repository před tímto helperem. Bez I/O; původní metoda vykonána s výslovným normalizačním providerem, nikoli plným registrem zdrojů.

**Druh důkazu:** Původní vybrané tělo/model ve vykonaných případech; vnější služby a celé prostředí mají uvedené náhrady.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-02647e537ea9009f"></a>
### `_points_of_source.lambda#1`

**ID:** `SYMBOL-02647e537ea9009f` · **Umístění:** `backend/routers/garmin_ciq.py:2597`

**Pojmenovaná událost:** `garminCurrent.sourcePointTimestamp`.

```python
lambda item
```

Vrátí čas dvojice jako stabilní klíč řazení vybraného zdroje.

**Vstupy, výsledek, účinky a meze:** Událost garminCurrent.sourcePointTimestamp přebírá (timestamp,value) a vrací item[0]. Používá ji _points_of_source.sort; samostatně nic nefiltruje ani nededuplikuje. Stabilita Python sort znamená zachování vstupního pořadí při shodném čase, což ovlivňuje další volbu prvního/posledního bodu. Tělo je připnuté raw symbolID a SHA, pořadové lambda jméno se nepřenáší automaticky na jinou revizi. Vykonáno přes původní sort.

**Druh důkazu:** Původní vybrané tělo/model ve vykonaných případech; vnější služby a celé prostředí mají uvedené náhrady.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-8a3767dc8922568f"></a>
### `_series_for_watch`

**ID:** `SYMBOL-8a3767dc8922568f` · **Umístění:** `backend/routers/garmin_ciq.py:2612`

```python
_series_for_watch(readings, source_id: Optional[str], now: datetime, unit: str) -> Optional[CurrentSeries]
```

Zobrazí body vybraného zdroje ve 36 pětiminutových oknech s výslovnými mezerami.

**Vstupy, výsledek, účinky a meze:** Přijímá již dotázaná čtení, nullable source_id, now a jednotku. Pro chybějící zdroj vrátí None. Start=floor(int(now.timestamp())/300)×300−35×300, values je 36 null. Z _points_of_source přeskakuje celé epochové sekundy před start nebo nad int(now), zbytek ukládá do indexu(t−start)//300 přes _to_display_unit. V okně vyhraje pozdější seřazený čas, při shodném času poslední stabilní vstup. Bez interpolace; samé null→None. Celosekundový helper sám může přijmout budoucí zlomek stejné sekundy, normální repository používá přesné timestamp<=now. Limit 200 dotazu před filtrem zdroje může zkrátit starší část řady. Neprovádí SQL/HTTP ani výběr hlavního zdroje; původní helper a složení s přesným repoSQL byly ověřeny na syntetických datech.

**Druh důkazu:** Původní vybrané tělo/model ve vykonaných případech; vnější služby a celé prostředí mají uvedené náhrady.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-9ffd203555a995f4"></a>
### `_delta_for_watch`

**ID:** `SYMBOL-9ffd203555a995f4` · **Umístění:** `backend/routers/garmin_ciq.py:2637`

```python
_delta_for_watch(readings, chosen, unit: str) -> Optional[float]
```

Spočítá zobrazovací rozdíl hlavní hodnoty vůči nejbližšímu staršímu bodu kolem pěti minut.

**Vstupy, výsledek, účinky a meze:** Přijímá počáteční dotázaná čtení, chosen se source_id/timestamp/value a jednotku. Chybějící source_id nebo vhodný referenční bod vrací None. Naivní chosen.timestamp označí UTC; cíl je chosenčas−5 min. Kandidát musí mít stejný zdroj, ležet přísně před chosen a nejvýše 2 min od cíle včetně rovnosti. Při stejné vzdálenosti ponechá starší čas, při shodném čase první stabilní vstup. Rozdíl vypočte z nezaokrouhlených mmol/L a teprve potom round(...,1), nebo float(round(diff×18)) pro mg/dL; přičtení 0,0 normalizuje zápornou nulu. Není rychlostí za minutu ani rozdílem dvou již zaokrouhlených čísel displeje. Bez I/O a bez klinického rozhodnutí.

**Druh důkazu:** Původní vybrané tělo/model ve vykonaných případech; vnější služby a celé prostředí mají uvedené náhrady.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

## Původní testový modul — pouze zdrojový přezkum

Třináct testů a devět dalších fixture/pomocných definic níže nebylo tímto dokumentačním během spuštěno. Popis očekávání testu není tvrzením, že prošel. Původní fixture používá paměťovou SQLite, ale importuje také celou aplikaci/konfiguraci; náš důkaz vykonává vybraná původní těla odděleně.

<a id="symbol-3e66a293ec8282f4"></a>
### `setup_schema`

**ID:** `SYMBOL-3e66a293ec8282f4` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:57`

```python
setup_schema()
```

Zajišťuje prázdné testovací přepsání session fixture místo společné přípravy schématu.

**Vstupy, výsledek, účinky a meze:** Generator pouze yieldne, nemá vlastní SQL nebo úklid. Modul poskytuje samostatnou db fixture pro SQLite. Posouzeno čtením; původní pytest suite tímto dokumentačním během spuštěná nebyla.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-2a18c20641022b38"></a>
### `_cisty_stav`

**ID:** `SYMBOL-2a18c20641022b38` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:63`

```python
_cisty_stav(monkeypatch)
```

Před a po každém testu čistí cache statistik a přesměruje informační IOB závislosti.

**Vstupy, výsledek, účinky a meze:** Autouse fixture importuje bolusovou službu, přes monkeypatch nahrazuje _compute_server_iob a _newest_dose_age_seconds, volá cws.clear_cache před i po yield. Její běh by měnil pouze zvolený testovací proces, ale původní importy konfigurace/aplikace nebyly v dokumentačním ověření spuštěné. Není důkazem původního výpočtu IOB nebo stáří dávky.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-2ff4720212566fd2"></a>
### `_cisty_stav._iob`

**ID:** `SYMBOL-2ff4720212566fd2` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:67`

```python
_iob(_db, _user_id)
```

Vrací pevné informační IOB pro původní testy odpovědi hodinek.

**Vstupy, výsledek, účinky a meze:** Async helper ignoruje dodané db/user_id a vrací 1,5 U. Je nahrazením výpočtu, nikoli vlastním modelem inzulinu. Používá jej monkeypatch rodičovské fixture; pouze zdrojový přezkum původního testu.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-c19b88922dbee286"></a>
### `_cisty_stav._age`

**ID:** `SYMBOL-c19b88922dbee286` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:70`

```python
_age(_db, _user_id, _now)
```

Vrací pevné stáří nejnovější dávky pro původní testy odpovědi.

**Vstupy, výsledek, účinky a meze:** Async helper ignoruje db/user_id/now a vrací 600 sekund. Neprovádí dotaz ani kontrolu skutečných dávek. Rodičovská fixture jej naváže na _newest_dose_age_seconds; jen zdrojový přezkum.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-badbbe642c6fb38d"></a>
### `zapnuto`

**ID:** `SYMBOL-badbbe642c6fb38d` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:81`

```python
zapnuto(monkeypatch)
```

Zapne nový vypínač na testovací instanci Settings po dobu vybraného testu.

**Vstupy, výsledek, účinky a meze:** Pomocí monkeypatch nastaví garmin_cifernik_data=True. Nemění soubor konfigurace, nevolá deploy/restart a neprokazuje zapnutí na serveru. Původní fixture byla přečtená; dokumentační runtime používá vlastní explicitní RAM settings provider.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-faf845122e7a1a9c"></a>
### `db`

**ID:** `SYMBOL-faf845122e7a1a9c` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:86`

```python
db()
```

Vytvoří a uklidí paměťovou databázovou relaci pro původní 13 testů.

**Vstupy, výsledek, účinky a meze:** Async fixture vytváří sqlite+aiosqlite:///:memory:, původní tabulku GlucoseReading a úzké ruční tabulky user_profiles/user_app_settings. Vydá session a ve finally ji zavře a dispose engine. Nemá plné schéma dávek, proto IOB nahrazuje jiná fixture. Jen zdrojový rozbor; nelze vykazovat běh PostgreSQL/migrací ani spuštění této fixture z našich vybraných SQL nosičů.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-b8b12dac699db625"></a>
### `_vloz`

**ID:** `SYMBOL-b8b12dac699db625` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:115`

```python
_vloz(db, body, *, source: str='dexcom_share', tag: str='a') -> None
```

Vloží syntetická CGM měření s relativním časem do dodané testové relace.

**Vstupy, výsledek, účinky a meze:** Přebírá dvojice minut před NOW/mmol/L, source defaultdexcom_share a texttag. Vytváří původní GlucoseReading proUSER 1 s is_calibration/is_deleted false, quality_flag null a deterministickým idempotency_key; potom commit. Samotný helper neověřuje, že dodaná session je paměťová; to zajišťuje jeho testovací fixture. Původní tělo nebylo spuštěné, žádná reálná měření vložená.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-104cb9ca0200c33f"></a>
### `_rada_po_5_min`

**ID:** `SYMBOL-104cb9ca0200c33f` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:133`

```python
_rada_po_5_min(od_min: float, pocet: int, start: float=6.0, krok: float=0.1)
```

Připraví testová měření s pětiminutovou kadencí a předem danými hodnotami.

**Vstupy, výsledek, účinky a meze:** Vrací dvojice (od_min+5 k,round(start+krok×(pocet−1−k),1)); defaultstart 6 mmol/L a krok 0,1 mmol/L. Nevytváří objekt modelu ani SQL. Časy jsou relativní proti testovému NOW a pořadí generátoru jde od nejnovějšího dozadu. Původní helper má zdrojový druh důkazu.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-c02f9fa144545b3d"></a>
<a id="symbol-0ff0324ce3fda2be"></a>
### `test_vychozi_vypinac_je_zapnuty_od_1_44_0_2026_10_23`

**ID:** `SYMBOL-0ff0324ce3fda2be` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:142`

```python
test_vychozi_vypinac_je_zapnuty_od_1_44_0_2026_10_23() -> None
```

Hlídá výchozí zapnutí nové řady a delty od backendu 1.44.0.

**Vstupy, výsledek, účinky a meze:** Původní async test tvrdí settings.garmin_cifernik_data is True. Jeho komentář navazuje na majitelovo hlášení widgetu 1.29.0 na hodinkách. Explicitní vypnutí dále prověřuje samostatný sousední test. Nepotvrzuje hodnotu skutečného prostředí nebo deploy. V dokumentaci pouze přečten; vlastní oddělená kontrola čte default z AST bez načítání Settings/.env.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-072c166b8229bc0d"></a>
### `test_vypnuto_neposila_radu_ani_deltu_2026_10_23`

**ID:** `SYMBOL-072c166b8229bc0d` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:148`

```python
test_vypnuto_neposila_radu_ani_deltu_2026_10_23(db, monkeypatch) -> None
```

Ověřuje podle zdroje testu hlavní glykémii při vypnutých doplňcích.

**Vstupy, výsledek, účinky a meze:** Vloží 36 pětiminutových bodů, nastavíflagfalse, zavolá build_current_payload a požaduje nenull glucose, deltaNone a seriesNone. Neověřuje vynechání JSON klíčů při HTTP serializaci. Původní pytest test nebyl spuštěný; podobné hranice mají samostatné vykonané RAM případy dokumentace.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-f6febd89d6728d4c"></a>
### `test_rada_ma_36_oken_po_5_min_zarovnanych_2026_10_23`

**ID:** `SYMBOL-f6febd89d6728d4c` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:164`

```python
test_rada_ma_36_oken_po_5_min_zarovnanych_2026_10_23(db) -> None
```

Kontroluje tvar a poslední hodnotu pravidelné testové řady.

**Vstupy, výsledek, účinky a meze:** Se zapnutým flagem vloží 36 bodů, požaduje start 09:05 UTC,step 300,délku 36 a poslední values stejnou jako glucose pro jeho konkrétní vstup. Netestuje obecnou úplnost vícezdrojového dotazu s limitem 200. Zdrojový přezkum původního testu, nikoli vykázané pytestpass.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-bc7377685f8d7875"></a>
### `test_mezera_je_null_nikdy_nula_2026_10_23`

**ID:** `SYMBOL-bc7377685f8d7875` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:178`

```python
test_mezera_je_null_nikdy_nula_2026_10_23(db) -> None
```

Kontroluje reprezentaci třicetiminutové díry uvnitř pravidelné řady.

**Vstupy, výsledek, účinky a meze:** Vynechá 6 pětiminutových bodů v relativním intervalu 60–90 min, požaduje šestNone a žádnou nulu. Je to očekávání pro tyto testové vstupy, ne zákaz skutečné číselné nuly ve schématu. Pouze čtený původní test.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-fb6e64530366bfa2"></a>
### `test_rada_nemicha_zdroje_2026_10_23`

**ID:** `SYMBOL-fb6e64530366bfa2` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:191`

```python
test_rada_nemicha_zdroje_2026_10_23(db) -> None
```

Kontroluje, že se hodnoty dvou odlišných zdrojů nemíchají v grafu.

**Vstupy, výsledek, účinky a meze:** Vloží po 36 bodech nízké a vysoké série proDexcom/Libre, podle hlavní hodnoty rozhodne očekávanou skupinu a požaduje stejnost skupiny všech nenull bodů. Celkových 72 řádků nedosáhne limitu 200, proto test nepokrývá zkrácení tříhodinového okna při dvou minutových zdrojích. Test nebyl zde spuštěn.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-bd2c6b21beecc874"></a>
### `test_rada_nebere_nic_z_budoucnosti_ani_starsi_3_h_2026_10_23`

**ID:** `SYMBOL-bd2c6b21beecc874` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:204`

```python
test_rada_nebere_nic_z_budoucnosti_ani_starsi_3_h_2026_10_23(db) -> None
```

Kontroluje vyloučení přidaného budoucího a příliš starého bodu.

**Vstupy, výsledek, účinky a meze:** K běžné řadě přidá syntetickou 20 mmol/L desetminut v budoucnosti a 200 minut v minulosti a požaduje, aby se 20 neobjevila ve values. Neřeší zlomky sekundy přímého helperu ani ostatní časové zóny. Původní DB pytest pouze přečtený.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-af1ca78dd05d2064"></a>
### `test_rada_v_mg_dl_jako_glukoza_2026_10_23`

**ID:** `SYMBOL-af1ca78dd05d2064` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:214`

```python
test_rada_v_mg_dl_jako_glukoza_2026_10_23(db) -> None
```

Kontroluje společnou zobrazovací jednotku grafu a hlavního čísla.

**Vstupy, výsledek, účinky a meze:** Zapíše glucose_unit=mg/dL do ruční testové tabulky nastavení, commitne a požaduje unitmg/dL, posledníbod==glucose a celočíselné nenull hodnoty. Nezmění kanonické mmol/L uložených CGM. Původní test zde nespuštěný.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-32a7ae1d58d62d75"></a>
### `test_delta_proti_mereni_pred_5_min_2026_10_23`

**ID:** `SYMBOL-32a7ae1d58d62d75` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:234`

```python
test_delta_proti_mereni_pred_5_min_2026_10_23(db) -> None
```

Kontroluje kladný rozdíl proti bodu staršímu přesně pětminut.

**Vstupy, výsledek, účinky a meze:** Tři syntetické hodnoty před 1/6/11 minutami 7,4/7,1/6,9 mmol/L mají vyústit v glucose 7,4 a delta 0,3. Nejde o ověření predikce nebo klinické významnosti změny. Pouze zdrojový přezkum tohoto pytest testu.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-4c8d37b206cf7d10"></a>
### `test_delta_klesajici_je_zaporna_2026_10_23`

**ID:** `SYMBOL-4c8d37b206cf7d10` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:244`

```python
test_delta_klesajici_je_zaporna_2026_10_23(db) -> None
```

Kontroluje znaménko poklesu ve zobrazovacím rozdílu.

**Vstupy, výsledek, účinky a meze:** Dvě měření 6,0 a 6,8 mmol/L s odstupem 5 min mají dát delta−0,8. Nevytváří alarm nebo návrh sacharidů. Původní pytest test přečtený, samostatná původní funkce vykonaná v novém dokumentačním nosiči.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-f5e45d68f3d054da"></a>
### `test_delta_bez_mereni_pred_5_min_je_null_2026_10_23`

**ID:** `SYMBOL-f5e45d68f3d054da` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:253`

```python
test_delta_bez_mereni_pred_5_min_je_null_2026_10_23(db) -> None
```

Kontroluje chybějící referenci mimo toleranci delty.

**Vstupy, výsledek, účinky a meze:** Hlavní 7,4 mmol/L před 1 min a druhý 6,0 před 16 min mají zachovat hlavní číslo a dát deltaNone. Neprovádí interpolaci. Testový zdroj neověřuje přesné±2 min hrany, které doplňují samostatné dokumentační případy.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-cf8f9f5bc45ba0b1"></a>
### `test_delta_v_mg_dl_2026_10_23`

**ID:** `SYMBOL-cf8f9f5bc45ba0b1` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:264`

```python
test_delta_v_mg_dl_2026_10_23(db) -> None
```

Kontroluje převod rozdílu do mg/dL po změně jednotky.

**Vstupy, výsledek, účinky a meze:** Pro 7,4−7,1 mmol/L očekává zaokrouhlených 5 mg/dL po násobení 18, nikoli rozdíl odděleně zaokrouhlených hlavních čísel. Nastavení vloží do testové tabulky. Původní pytest test nebyl spuštěn.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-9e6c8a4f10db5d62"></a>
### `test_selhani_rady_neshodi_glykemii_2026_10_23`

**ID:** `SYMBOL-9e6c8a4f10db5d62` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:282`

```python
test_selhani_rady_neshodi_glykemii_2026_10_23(db, monkeypatch) -> None
```

Kontroluje zamýšlenou ochranu hlavní hodnoty při výjimce grafového helperu.

**Vstupy, výsledek, účinky a meze:** Monkeypatch nahradí _series_for_watch vyhazující funkcí, vloží dvě hodnoty a požaduje glucose 7,4 při delta/seriesNone. Tím by se zkoušela výjimka Pythonu, nikoli otrávená PostgreSQL transakce nebo dostupnost skutečného serveru. Testový zdroj pouze přečtený.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-2a2cdb061892c9c6"></a>
### `test_selhani_rady_neshodi_glykemii_2026_10_23._boom`

**ID:** `SYMBOL-2a2cdb061892c9c6` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:283`

```python
_boom(*_a, **_k)
```

Vyvolá řízenou výjimku místo sestavení testového grafu.

**Vstupy, výsledek, účinky a meze:** Přijímá libovolné args/kwargs a vždy vyhodí RuntimeError s testovým textem. Rodičovský test jej naváže monkeypatchem na _series_for_watch. Žádný vlastní SQL, síť nebo oprava dat; původní testový helper se zde nevykonal.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).

<a id="symbol-0d618a564b00992e"></a>
### `test_bez_dat_zustava_204_2026_10_23`

**ID:** `SYMBOL-0d618a564b00992e` · **Umístění:** `backend/tests/test_garmin_cifernik_data_2026_10_23.py:296`

```python
test_bez_dat_zustava_204_2026_10_23(db) -> None
```

Kontroluje chybějící celé tělo při úplné absenci CGM.

**Vstupy, výsledek, účinky a meze:** Se zapnutým flagem a prázdnou testovou databází požaduje None z build_current_payload. Samotný test přímo nevolá HTTP endpoint, takže 204 je návazná smlouva get_current, nikoli jeho pozorovaný HTTP výsledek. Původní pytest test pouze zdrojově přezkoumaný.

**Druh důkazu:** Pouze čtení původního testového zdroje; pytest neproveden.

**Souvislosti:** [Vypínač, zdroj, řada, delta a limit dotazu](../../technika/garmin-cifernik-server.md); [současná odpověď](../../api/schema/CurrentResponse.md).
