# Skóre, noční vzorec, čerstvost a reportový trend

[Reference](../README.md) · [Technický výklad](../../technika/statistiky-signaly-trendy.md) · [Bodová pravidla](../../medicina/rizikove-skore-a-nocni-vzorec.md)

Zbývajících 15 symbolů statistického routeru,126 izolovaných kontrol. Spolu s CGM, jídelní, ISF a výživovou referencí pokrývá všech 48 symbolů routeru. [Platnost](../../zmeny/vydani.md).


**Platnost statistického routeru:** všech 48 současných definic má zachovanou identitu a přezkum celého zdroje z 23. října. Rozdíl obsahuje pouze dvě přídavná pole mezilehlých CGM pásem a jejich předání v obou odpovědích. Předchozí kontroly ostatních větví zůstaly zachované bez nového spuštění. [33 cílených kontrol a meze](../../vyvoj/overeni-dokumentace.md#overeni-statistiky-pasma-20261023). Přezkum nerozšiřuje platnost dalších zdrojů případně uvedených na této stránce.

## Modul `backend/routers/statistics.py`

<a id="symbol-1749d2fc4654d72d"></a>
### `HypoRiskScoreResponse`

**ID:** `SYMBOL-1749d2fc4654d72d` · **Umístění:** `backend/routers/statistics.py:857`

```python
HypoRiskScoreResponse(BaseModel)
```

Přenáší okamžité bodové skóre a dostupné vstupy.

**Vstupy, výsledek, účinky a meze:** score integer a risk_level text, volitelné CGM mmol/l, trend, IOB U, Body Battery a stress; seznam přispívajících faktorů a čas výpočtu. cgm_age_min je volitelné stáří měření v minutách, nikoli stáří HTTP odpovědi. Chybějící vstupy mají None, přesto skóre může být 0/low. Nemá samostatný příznak úplnosti ani procentní pravděpodobnost. Pydantic vytváří vlastní seznam faktorů pro každou instanci.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-ce683c9b08e5853f"></a>
### `get_hypo_risk`

**ID:** `SYMBOL-ce683c9b08e5853f` · **Umístění:** `backend/routers/statistics.py:877`

```python
get_hypo_risk(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vrátí bodové skóre pro přihlášený účet.

**Vstupy, výsledek, účinky a meze:** GET /statistics/hypo-risk bez volby období; pouze await calculate_risk_score(db,current_user.id). Nepřidává dostupnostní bránu, cache, klinickou interpretaci ani oznámení. Výjimku volané funkce nechá propagovat. Skóre používá také serverový monitor a mobilní pozadí; samotný GET nic neodesílá.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-526082a5ca128c6e"></a>
### `_cgm_age_min`

**ID:** `SYMBOL-526082a5ca128c6e` · **Umístění:** `backend/routers/statistics.py:889`

```python
_cgm_age_min(ts, now: datetime) -> Optional[float]
```

Spočítá stáří konkrétního CGM bodu pro výstup skóre.

**Vstupy, výsledek, účinky a meze:** Jiný typ než datetime vrátí None; naivní čas označí UTC. Rozdíl now−ts omezí nejméně na 0, převede na minuty a zaokrouhlí na 1 místo. Budoucí bod má tedy stáří 0, není zde odmítnut. Očekává použitelný now pro odečtení aware času. Bez čtení nebo zápisu.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-1342e7da0ddd6799"></a>
### `calculate_risk_score`

**ID:** `SYMBOL-1342e7da0ddd6799` · **Umístění:** `backend/routers/statistics.py:898`

```python
calculate_risk_score(db: AsyncSession, user_id: int) -> HypoRiskScoreResponse
```

Složí CGM, uložené IOB a Garmin vstupy do vlastního bodového pravidla.

**Vstupy, výsledek, účinky a meze:** Čte nejvýše 60 CGM účtu od now−20min sestupně, bez horní meze a filtrů kalibrace/kvality; smazané řádky vylučuje (`GlucoseReading.is_deleted.is_(False)`, RUN8 R1, 5. 11. 2026: smazaná ruční glykémie není vstup). Profilová preference řídí původní select_for_alarm; čerstvý trend bere celou načtenou rodinu zdroje. Bez čerstvého výběru select_current a nejvýše 4 řádky vybraného zdroje plus ruční/neznámé; nejnovější ruční bod může určovat hodnotu. Trend=(první−poslední)/minuty, při nulovém trvání 0. Přesné bodování a precedence viz matematická karta. IOB poslední od−10min, legacy Garmin poslední od−15min, obojí bez horní now. Skóre max 100; úrovně 30/50/70. Chybějící vstupy nepřidají body, prázdná sada vrátílow0. Není zde léčebný návrh ani přímé odeslání alarmu.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-5b73e2cb104e380c"></a>
### `SourceFreshness`

**ID:** `SYMBOL-5b73e2cb104e380c` · **Umístění:** `backend/routers/statistics.py:1050`

```python
SourceFreshness(BaseModel)
```

Popíše dostupnost a stáří jednoho sledovaného wearable zdroje.

**Vstupy, výsledek, účinky a meze:** key/label/kind, last_ts a age_minutes mohou být None; expected_interval_min není ještě celá mez zastarání, tu násobí faktor registru. ever znamená existenci kotvy, stale překročení meze. action_hint a anchor jsou volitelné. configured defaultTrue, state volitelný pro starší kontrakt; nový handler vrací ok/stale/never_arrived. Vynechaný zdroj není tento objekt s nulovým stářím. Schéma neomezuje kind/state na enum.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-2b0c6f94d25f3080"></a>
### `SourceFreshnessResponse`

**ID:** `SYMBOL-2b0c6f94d25f3080` · **Umístění:** `backend/routers/statistics.py:1078`

```python
SourceFreshnessResponse(BaseModel)
```

Sdružuje čerstvost vrácených zdrojů a čas výpočtu.

**Vstupy, výsledek, účinky a meze:** sources může být prázdný seznam, server_time je text času serveru. Nevytváří povinné řádky pro všechny zdroje a neříká, že nevrácený zdroj nikdy neměl historii. Neměří doručení oznámení.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-2b406d2ec4d2c6de"></a>
### `_as_utc`

**ID:** `SYMBOL-2b406d2ec4d2c6de` · **Umístění:** `backend/routers/statistics.py:1083`

```python
_as_utc(dt: Optional[datetime]) -> Optional[datetime]
```

Umožní bezpečné porovnání naivní časové kotvy s UTC now.

**Vstupy, výsledek, účinky a meze:** None zachová. Naivní datetime opatří UTC, již aware objekt vrátí beze změny včetně původního offsetu; název neznamená normalizaci každého aware času na offset 0. Odečítání aware hodnot s různými pásmy je platné. Nevynucuje platnost typu jiného než očekávaný datetime.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-12e4bb09dd9af8d6"></a>
### `_oura_freshness_anchor`

**ID:** `SYMBOL-12e4bb09dd9af8d6` · **Umístění:** `backend/routers/statistics.py:1092`

```python
_oura_freshness_anchor(db: AsyncSession, user_id: int) -> tuple[Optional[datetime], Optional[str]]
```

Zachovává kompatibilní jméno pro získání kotvy Oury.

**Vstupy, výsledek, účinky a meze:** Lazy import centrálního wearable_source_registry a await spec_for(oura).freshness.anchor(db,user_id). Vrací pár čas/původ. Sama nic nepočítá a nemá lokální fallback/catch; definice skutečné kotvy je v registru. Ověřeno delegování do explicitní náhrady kotvy.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-a88061efadf38a8e"></a>
### `_oura_token_dead`

**ID:** `SYMBOL-a88061efadf38a8e` · **Umístění:** `backend/routers/statistics.py:1108`

```python
_oura_token_dead(db: AsyncSession, user_id: int) -> bool
```

Načte záznam spojení Oury a předá rozhodnutí sdílenému pravidlu.

**Vstupy, výsledek, účinky a meze:** SELECT OuraToken podle user_id, scalar; pak oura_auth_service.needs_reconnect(token). Tento helper neobnovuje token ani nečte jeho tajné řetězce. Sdílená kontrola posuzuje expires_at více než 6h po platnosti; jde o pravidlo implementace, nikoli přímý důkaz konkrétního selhání poskytovatele. V testu pouze syntetické datum expirace v RAM.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-5ec482bf71358108"></a>
### `get_source_freshness`

**ID:** `SYMBOL-5ec482bf71358108` · **Umístění:** `backend/routers/statistics.py:1125`

```python
get_source_freshness(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> SourceFreshnessResponse
```

Vrátí stav čerstvosti připojených a sledovaných wearable zdrojů.

**Vstupy, výsledek, účinky a meze:** GET /statistics/source-freshness, zdroje a prahy z registru. Načte ownership, přeskočí freshnessNone a watchFalse ještě před kotvou. U sledovaného zdroje nejprve načte kotvu, pak kontroluje configured; odpojený zdroj může mít provedený čtecí dotaz, ale nevrátí řádek. Age může být záporné. Stale je strict age>interval*factor před round1. Oura stale+needs_reconnect přepíše hint na reconnect_oura. State stale/ok/never_arrived; configuredTrue. Bez per-source catch/savepoint a bez samostatné kontroly souhlasu v tomto handleru. Chyba kotvy může shodit celý výsledek. Žádné zápisy.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-c364c8bbf97bb7da"></a>
### `NightHypoPatternResponse`

**ID:** `SYMBOL-c364c8bbf97bb7da` · **Umístění:** `backend/routers/statistics.py:1205`

```python
NightHypoPatternResponse(BaseModel)
```

Přenáší počet dnů se shodou večerní dávky a nízkého CGM bodu.

**Vstupy, výsledek, účinky a meze:** should_alert bool, pattern_count int, timestamp lokálního výpočtu s offsetem. Počet není počet jednotlivých měření ani 15minutových epizod. False při absenci podkladů není doklad nepřítomnosti skutečných poklesů.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-ba2f439dbcd48c94"></a>
### `get_night_hypo_pattern`

**ID:** `SYMBOL-ba2f439dbcd48c94` · **Umístění:** `backend/routers/statistics.py:1216`

```python
get_night_hypo_pattern(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> NightHypoPatternResponse
```

Najde opakovaný časový souběh večerní rychlé dávky a nočního nízkého bodu.

**Vstupy, výsledek, účinky a meze:** GET /statistics/night-hypo-pattern bez parametrů. Profilové pásmo; načte 15dní, projde 14 minulých večerů, dnešek ne. Rapid>=1U, nesmazaná a is_primeFalse; dávka 18:00–22:00 včetně. CGM nemanuální, nekalibrační, nesmazané,<=now; mock a quality_flag nevyřazuje a neprovádí prioritu senzorů. Bod<3.9 v nočním okně 22:00–06:00 a0<odstup<=180min. Po první dvojici daný den počítá jednou. Alert od 2 dnů. Průnik podmínek znamená nejpozdější odpovídající bod v01:00. Jde o bodový vzorec, ne epizodové jádro ani důkaz příčiny.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-67923af4da854b35"></a>
### `MetricTrendPoint`

**ID:** `SYMBOL-67923af4da854b35` · **Umístění:** `backend/routers/statistics.py:1427`

```python
MetricTrendPoint(BaseModel)
```

Přenáší uloženou hodnotu metriky pro datum reportového snímku.

**Vstupy, výsledek, účinky a meze:** Date text YYYY-MM-DD, value float, metodikaOptionalint defaultNone. Metodika 1 znamená starší procenta z počtu,2 z času, ale model ani helper nevynucuje jen tyto integer hodnoty. Samotný float typ připustí nekonečno; přímá Pydantic JSON serializace ho mapovala na null. Běžná konečná hodnota přichází ze uložených metrik, zde se znovu nepočítá.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-42f3a467eaaa1452"></a>
### `MetricTrendResponse`

**ID:** `SYMBOL-42f3a467eaaa1452` · **Umístění:** `backend/routers/statistics.py:1438`

```python
MetricTrendResponse(BaseModel)
```

Vrátí řadu jedné metriky ze stejně dlouhých reportů.

**Vstupy, výsledek, účinky a meze:** metric je normalizovaný JSON klíč, period_days délka jednotlivého reportu, months délka hledání snímků. Points jsou vzestupně podle data; zlom_metodiky má default 2026-10-02. Počet měsíců zde znamená 30denní násobky, ne kalendářní hranice. Odpověď sama nedopočítává chybějící dny ani neporovnává klinický trend.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).

<a id="symbol-7bd9b01fd53f0ce9"></a>
### `get_metric_trend`

**ID:** `SYMBOL-7bd9b01fd53f0ce9` · **Umístění:** `backend/routers/statistics.py:1461`

```python
get_metric_trend(metric: str=Query(default='tir', max_length=30), months: int=Query(default=12, ge=1, le=36), period_days: int=Query(default=14, ge=7, le=90), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> MetricTrendResponse
```

Přečte historické hodnoty jedné metriky z uložených reportových snímků.

**Vstupy, výsledek, účinky a meze:** GET /statistics/metric-trend: metric tir/max30znaků, months 12 v1–36, period_days14 v7–90. Trim/lower a14 aliasů; přímé známé klíče přijímá, neznámý vrací 400 před DB. Lokální datum now−months*30, účet a přesný period_days, generated_at>=since, bez horní meze, sortasc. decrypt_json pro každý snímek, chybějící/falsy metriky nahrazuje{}; jen isinstance(int,float) vstupuje do bodu, takže True→1, číselný text se přeskočí. Metodiku určuje původní report_html helper. Žádná nová statistika, cache, interpolace ani přepis snímků. Chyba dešifrování propaguje; skutečné dešifrování nebylo v dokumentačním ověření použito.

**Souvislosti:** [Čerstvost a trend](../../technika/statistiky-signaly-trendy.md), [matematika skóre a nočního vzorce](../../medicina/rizikove-skore-a-nocni-vzorec.md), [priorita CGM](../../technika/cgm-zdroje-a-kvalita.md), [monitor](../../technika/prepocty-monitory.md), [API](../../api/operace/statistics.md).
