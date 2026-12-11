# Reference: serverové ukazatele možné nemoci

Tři individuální source-only kontrakty. Původní raw signatury a ID zachovány, přesné nové AST ranges/SHA jsou v pracovní evidenci. Klinické ani runtime ověření neproběhlo.

<a id="symbol-fdf91aa86ca98712"></a>

## _cz_cislo

`SYMBOL-fdf91aa86ca98712` · `backend/services/sick_day_service.py:67`–`69`

```python
_cz_cislo(hodnota: float, desetinna: int=1) -> str
```

**Účel:** Naformátuje číslo do pevného desetinného textu s českou čárkou pro popis indikátorů.

**Vstupy a jednotky:** hodnota: float, desetinna:int=1 podle anotací. Helper nevaliduje typ, konečnost, počet desetinných míst ani fyziologickou přípustnost.

**Výstup:** String formátu f s přesností desetinna, všechny tečky nahrazené čárkou. Např. výstupní jazyk je pevný český formát, nikoli volba locale nebo jednotkový převod.

**Postup a hranice:** F-string {hodnota:.{desetinna}f}, potom replace(dot,comma). Volající pro teplotu používá default 1, pro percent ukazatele 0.

**Vedlejší účinky:** Žádné IO, mutace, hodiny, překladový katalog nebo sdílený stav.

**Chyby a limity:** Bez catch; nevhodná hodnota/formátovací typ nebo neplatná přesnost může propagovat chybu. Samotný helper neodmítá NaN/inf a neurčuje klinický význam zaokrouhleného čísla.

**Volající:** Jen sestav_text_nemoci: teplota přímo, HRV/RHR podíly vynásobené100. Externí aktivní caller nenalezen.

**Čas a souběh:** Synchronní stateless formátování bez cache; přesnost textu nevstupuje do severity prahů, které byly vyhodnoceny z původních hodnot.

<a id="symbol-b558c5276166b3f7"></a>

## sestav_text_nemoci

`SYMBOL-b558c5276166b3f7` · `backend/services/sick_day_service.py:72`–`104`

```python
sestav_text_nemoci(severity: str, *, temp_dev: float, hrv_drop_pct: float, rhr_rise_pct: float, zdroj: str='Oura') -> tuple[str, str]
```

**Účel:** Sestaví nadpis a jediný pevný český text informativního upozornění z dané severity a číselných indikátorů; sama nemoc nerozpoznává.

**Vstupy a jednotky:** severity str; keyword temp_dev v °C odchylce, hrv_drop_pct a rhr_rise_pct jako podíly (0.18 znamená 18%), volitelný zdrojový popisek zdroj=Oura. Žádná DB, datum, CGM ani dávka.

**Výstup:** Tuple(nadpis,text). Přesně severity==warning má nadpis Tělo pod zátěží, všechny jiné řetězce Možná nemoc. Text je stejná šablona pro všechny severity, mění se pouze vložený zdroj a seznam ukazatelů.

**Postup a hranice:** Ukazatele přidá v pořadí teplota při temp_dev>0.3, HRV při drop>0.10, RHR při rise>0.10; teplotu formátuje na 1 desetinu, procentní podíly krát 100 na 0 míst. Bez ukazatele použije obecné noční ukazatele. Dosadí zdroj a spojení comma-space do SICK_DAY_TEXT_SABLONA. Hodnota11,1 je pouze konstanta textu o ketonech, netestuje se tu aktuální glykémie.

**Vedlejší účinky:** Vytváří nový seznam a řetězce; žádné IO, překladač, mutace vstupů, změna dávky nebo vykonání recommended action. Zdrojový popisek se interpoluje bez vlastní validace.

**Chyby a limity:** Bez catch, typové porovnávací/aritmetické/formátovací chyby propagují. Severity se nevaliduje na enum a nepřepočítá se z indikátorů; může vrátit silnější nadpis i pro neznámý kód. Výběr textových ukazatelů není totožný se severity spouštěči, např. HRV10% je textový práh, ne samostatný warning trigger.

**Volající:** check_sick_day_indicators až po zjištění severity. Mobilní SickDayResult.text/nadpis zpracuje serverový text a má samostatnou starší-server fallback konstantu; není Python callerem této funkce.

**Čas a souběh:** Bez hodin, stáří dat nebo own locale; šablona je česká. Žádné callbacky nebo cache. Medicínské věty ve zdroji jsou produktový text čekající podle komentáře na odborné schválení, nikoli nově ověřená klinická autorita této dokumentace.

<a id="symbol-326073b8866a721e"></a>

## check_sick_day_indicators

`SYMBOL-326073b8866a721e` · `backend/services/sick_day_service.py:107`–`247`

```python
check_sick_day_indicators(db: AsyncSession, user_id: int) -> dict | None
```

**Účel:** Ze serverových Oura nočních údajů vybere informativní stupeň zátěže a připraví odpověď s indikátory a textem; automaticky neupravuje dávku a nepotvrzuje diagnózu.

**Vstupy a jednotky:** AsyncSession a user_id. Z profilu přes resolve_user_timezone/today_prague zjistí kalendářní dnešek, pak OuraDailySleep z okna today−8..today a nejnovější OuraDailyReadiness pro daného uživatele. Pracuje s teplotní odchylkou v°C a relativním HRV/RHR; zdrojové HRV a průměrný tep nepřevádí mezi jednotkami. Jiná wearable priorita ani CGM se nečte.

**Výstup:** None při méně než 3 sleep řádcích, noci starší než 3 dny, chybějící truthy HRV/RHR baseline nebo bez severity triggeru. Jinak dict detected=true,severity,date,data_age_days,temp_deviation,HRV/RHR hodnoty+baseline a změny v procentech,sleep_score,readiness_score,nadpis,text a recommended_actions=[tentýž text]. None není rozlišení normálních a nedostatečných dat.

**Postup a hranice:** Lokální today, sleep SELECT pro user/date>=today−8 a <=today, DESC. Latest první, baseline zbytek, MIN3 je počet všech sleep řádků. Age>3 zaloguje stale a None. Baseline HRV/RHR filtr truthy, obojí musí mít hodnoty, pak mean. Latest temp=temperature_deviation or0; HRV/RHR=latest hodnota or příslušný mean. Relativní drop/rise podíly vypočte jen při kladné baseline, jinak 0. Readiness SELECT pro user bez datumového filtru DESC LIMIT1. Severity: urgent při temp>0.8 nebo temp>0.5 &&HRVdrop>0.15; jinak alert při temp>0.5 nebo HRVdrop>0.20 nebo RHRrise>0.10; jinak warning při temp>0.3 &&HRVdrop>0.10, nebo následně temp>0.3 či HRVdrop>0.15. Bez triggeru None. Zavolá text helper a sestaví hodnoty, pro výstup podíly krát 100, teplota 2/HRV a RHR1 desetinné místo, pak log.

**Vedlejší účinky:** Timezone profilový read, sleep SELECT a při dostatečných datech readiness SELECT ještě před rozhodnutím severity. Log při stale a detected obsahuje user/age nebo ukazatele. Žádný vlastní HTTP fetch, DB add/update/commit/rollback, persistence detekce ani změna dávky. Předaná session může mít vlastní chování, které se zde nespouštělo.

**Chyby a limity:** Bez catch: DB/model/profile-zone/statistics/atributové/číselné a textové chyby propagují. Nemá všeobecný finite/typový/physiological guard. Chybějící a nulová latest teplota/HRV/RHR se přes or sloučí s neutrální náhradou, nevytváří unknown seznam. Původ starého sleep.score ani korekce skutečných dat se neověřuje. Readiness může patřit jiné/starší nebo i budoucí noci vůči sleep/today a není severity trigger.

**Volající:** backend/routers/oura.py:oura_sick_day_check v GET /api/v1/oura/sick-day-check s current_user.id. Route pouze None převede na detected=false; ostatní slovník vrací beze změny a sama nemá catch. Mobilní OuraApiClient -> dashboard banner a bolus calculator jsou další spotřebitelé. Dashboard load ukládá pouze detected=true, takže negativní odpověď zde sama nedokazuje vyčištění už uloženého banneru.

**Čas a souběh:** Today je pacientův lokální den, fallback profil→settings.tz→Prague. Datumové okno včetně obou mezí má až 9 kalendářních dnů; po MIN3 mohou zbýt jen 2 baseline řádky. Age přesně 3 dny se přijme, >3 odmítne. Readiness nemá vazbu na latest datum ani today; dotazy nejsou vlastní atomický snapshot a funkce nemá lock/cache. Všechna severity i textová porovnání jsou přísná >, nikoli >=. API false nerozlišuje nedostatečná, stará a bez-trigger data.

[Technický tok a společné limity](../../technika/ukazatele-mozne-nemoci.md).
