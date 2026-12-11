# Reference Oura a ranních souvislostí reportu

[Reference](../README.md) · [Modulový kontext](../../technika/report-oura-a-rano.md) · [Korelace](../../medicina/report-souvislosti.md)

17 jednotlivých definic: pět vztahů Oura, HRV trend, popis po snídani, probuzení a ranní okna včetně callbacků a ponechaného staršího helperu. Již popsané korelační a časové závislosti nejsou nové karty. Výklad uvádí přesný rozdíl společné události a HTML popisku prvního jídla.

## Modul `backend/routers/export_report.py`

<a id="symbol-ca80c0fd544392e6"></a>
### `oura_korelace`

**ID:** `SYMBOL-ca80c0fd544392e6` · **Umístění:** `backend/routers/export_report.py:1983`

```python
oura_korelace(oura_sleep: list, daily_tir: list, daily_tdd: list) -> list[dict]
```

Spáruje noční údaje Oura s denním standardním TIR či dávkou a vytvoří až pět reportových korelací. Hlavní builder výsledek předává do části Oura.

**Vstupy, výsledek, účinky a meze:** TIR mapuje jen z číselného tir_std_percent a číselného coverage_pct≥70; osobní tir_percent nenahrazuje chybějící standardní údaj. Denní TDD přijímá číselné tdd bez této TIR brány. Skóre spánku páruje s TIR následujícího dne, teplotu s TDD stejného, tep/HRV s TIR stejného a teplotu s TIR následujícího. Nula skóre/tepu/HRV je vynechaná, teplotní odchylka 0,0 platí; None se vynechá všude. Každou dvojici seznamů předá původní korelace_s_nejistotou s min_n=7; nespočitatelné r vynechá, slabé známé r ponechá. Vrací label/icon a r,n,ci_low,ci_high,sila,jiste. Samo neověřuje fyziologický rozsah, nededuplikuje noci a nerozlišuje příčinu. Běžný model Oura má jedinečnost účtu a data; přímý cizí seznam ji nemá zaručenou.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-f269a228339c5395"></a>
### `oura_korelace._dalsi`

**ID:** `SYMBOL-f269a228339c5395` · **Umístění:** `backend/routers/export_report.py:2005`

```python
_dalsi(den) -> str
```

Posune datum noci o jeden kalendářní den pro dvojice spánek/teplota versus následující TIR.

**Vstupy, výsledek, účinky a meze:** Vrací str(den+timedelta(days=1)). Používá se jako klíč datumové mapy, nikoli přičtení 24 hodin k měření. Přebírá datum ze struktury spánku; neparsuje text a nevytváří chybějící denní TIR. Chybný datový typ se šíří.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-389697073f0f8565"></a>
### `oura_korelace.lambda#1`

**ID:** `SYMBOL-389697073f0f8565` · **Umístění:** `backend/routers/export_report.py:2013`

```python
lambda s
```

Vybere score z nočního záznamu pro vztah se standardním TIR následujícího dne.

**Vstupy, výsledek, účinky a meze:** Vrací s.score. Jednotka je skóre vstupního záznamu, r je bezrozměrné. Nulu a None vyřazuje až okolní smyčka; callback sám rozsah nevaliduje ani nepřevádí readiness na skóre spánku.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-1b02ef1850e73b76"></a>
### `oura_korelace.lambda#2`

**ID:** `SYMBOL-1b02ef1850e73b76` · **Umístění:** `backend/routers/export_report.py:2015`

```python
lambda s
```

Vybere teplotní odchylku pro vztah k TDD stejného dne.

**Vstupy, výsledek, účinky a meze:** Vrací s.temperature_deviation; teplotní odchylka je v °C, následný denní TDD v inzulinových jednotkách. Okolí považuje 0,0 za platné, None za chybějící. Callback sám korelaci ani denní součet dávky nepočítá.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-8089da3a9b8ad4e2"></a>
### `oura_korelace.lambda#3`

**ID:** `SYMBOL-8089da3a9b8ad4e2` · **Umístění:** `backend/routers/export_report.py:2017`

```python
lambda s
```

Vybere průměrný noční tep pro vztah k TIR stejného dne.

**Vstupy, výsledek, účinky a meze:** Vrací s.average_heart_rate, přenášený v tepech/min. Nulu/None vynechá vnější smyčka, cílem je standardní TIR v procentech. Nehodnotí klinický stav, stáří ani důvod změny tepu.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-363d56814e86955e"></a>
### `oura_korelace.lambda#4`

**ID:** `SYMBOL-363d56814e86955e` · **Umístění:** `backend/routers/export_report.py:2019`

```python
lambda s
```

Vybere průměrné noční HRV pro vztah k TIR stejného dne.

**Vstupy, výsledek, účinky a meze:** Vrací s.average_hrv, projektový vstup HRV v ms. Nulu/None vynechá okolí. Nevybírá alternativní wearable, nemění jednotku a neposuzuje osobní normu; přebírá již zvolený noční Oura záznam.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-6fcd26e94db49475"></a>
### `oura_korelace.lambda#5`

**ID:** `SYMBOL-6fcd26e94db49475` · **Umístění:** `backend/routers/export_report.py:2021`

```python
lambda s
```

Vybere teplotní odchylku pro vztah ke standardnímu TIR následujícího dne.

**Vstupy, výsledek, účinky a meze:** Vrací stejné s.temperature_deviation jako teplotní vztah k TDD, ale okolní definice používá posun data o jeden den a jiný cíl.0,0je platné. Rozdíl párování se nesmí z názvu callbacku ztratit.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-87ca95e93e594bbe"></a>
### `hrv_trend_3_noci`

**ID:** `SYMBOL-87ca95e93e594bbe` · **Umístění:** `backend/routers/export_report.py:2051`

```python
hrv_trend_3_noci(hrvs: list) -> dict | None
```

Popíše trend průměru posledních tří platných nočních HRV vůči posledním nejvýše sedmi platným hodnotám. Hlavní Oura část jej předává dál i ke složce Wellness Score.

**Vstupy, výsledek, účinky a meze:** Vstup musí mít nejstarší noc první. Vynechá nepravdivé hodnoty a ostatní převede na float; potřebuje alespoň 5 platných. avg_7d je průměr h[-7:], avg_3_noci posledních 3, latest poslední hodnota. Přísně pod 85 % avg7 je klesajici, přísně nad 115 % stoupajici, jinak stabilni; porovnání používá nezaokrouhlené průměry. cv_7d je výběrová SD/avg7×100, při nekladném průměru 0. Zobrazené hodnoty mají 1 místo a n_noci=3 vyjadřuje krátké okno, ne počet všech vstupů. Nezná kalendářní mezery: posledních 7 hodnot není zaručeně 7 po sobě jdoucích nocí.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-588bd65f9f621222"></a>
### `po_snidani_popis`

**ID:** `SYMBOL-588bd65f9f621222` · **Umístění:** `backend/routers/export_report.py:2075`

```python
po_snidani_popis(jidla: list) -> dict
```

Vytvoří popis ranních jídel pomocí mediánu vrcholu glykémie, mediánu času vrcholu a počtu přispívajících dnů. Hlavní builder předává čisté a pokrytím vybrané odezvy.

**Vstupy, výsledek, účinky a meze:** Přebírá trojice čas/vrchol/minuty. Vynechá chybějící čas či vrchol a jídla mimo místní ranní blok 06≤hodina<12. Pro každý den vybere nejčasnější ZPŮSOBILÉ ranní jídlo; pokud první ranní jídlo nemá vrchol, může ho nahradit pozdější. Vlastní is_clean ani kvalitu CGM neověřuje. dni počítá všechny vybrané vrcholy, median_vrchol v mmol/L na 1 místo; median_min počítá jen známé časy a zaokrouhlí na celé minuty. Oba mediány tedy mohou mít jiný jmenovatel. Bez dat 0/None/None, známá nula je zahrnutá. Není to odhad příčiny nebo vhodnosti dávky.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-e80175c4b89600f4"></a>
### `vyber_cas_probuzeni`

**ID:** `SYMBOL-e80175c4b89600f4` · **Umístění:** `backend/routers/export_report.py:2140`

```python
vyber_cas_probuzeni(spanky: list, den, tz=None)
```

Vybere čas konce spánku pro konkrétní místní den z předaných kandidátů. Je obecný podle dat, zatímco současný načítací wrapper poskytuje jen Oura.

**Vstupy, výsledek, účinky a meze:** Kandidát je začátek nebo None, konec, zdroj. Uvažuje konce přísně po 03:00 a nejvýše 12:00 daného dne. Naivní časy označí za UTC. Přednost má kandidát s platným začátkem nejvýše 03:00, pak větší délka; při shodě stabilní první vstup. Značku zdroje do pořadí nepoužije. Bez začátku je délka 0, přesto konec může být přijat. Výsledek je původní vědomý konec, nemusí mít objekt stejné zóny jako parametr tz. Bez kandidáta None; nevaliduje obrácenou délku cizího záznamu.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-27acd389ad1c01c3"></a>
### `vyber_cas_probuzeni.lambda#1`

**ID:** `SYMBOL-27acd389ad1c01c3` · **Umístění:** `backend/routers/export_report.py:2166`

```python
lambda k
```

Řadicí callback upřednostní pokrytí 03:00 a délku spánku při výběru probuzení.

**Vstupy, výsledek, účinky a meze:** Vrací dvojici k[0],k[1] pro sestupné stabilní řazení kandidátů. Konec k[2] ani název zdroje do klíče nevstupují; stejné pokrytí a délka zachovají původní pořadí. Není to preference konkrétního zařízení.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-f940616108c7dedb"></a>
### `casy_probuzeni`

**ID:** `SYMBOL-f940616108c7dedb` · **Umístění:** `backend/routers/export_report.py:2170`

```python
casy_probuzeni(db, user_id: int, od_den, do_den) -> dict
```

Načte kandidáty Oura pro rozsah dnů a vytvoří mapu místní den→čas probuzení. Hlavní builder ji používá pro ranní okna.

**Vstupy, výsledek, účinky a meze:** SQL vybírá date/bedtime_start/bedtime_end jednoho účtu, s uloženým datem od_den−1 až do_den+1 včetně a nenulovým koncem. Kandidáty přeskupí podle skutečného místního data konce, teprve potom omezí na požadované dny a zavolá vyber_cas_probuzeni. Dotaz nemá vlastní pořadí; výběrové shody jsou stabilní jen vůči jeho vrácenému seznamu. Aktuálně nepřipojuje Health Connect/Garmin. Sám výjimky nezachytává, přestože komentář slibuje {}: hlavní builder ji chytí, použije {} a zapíše degradaci cas_probuzeni. RAM zkouška ověřila původní query konstrukci a odpověď explicitního nosiče, ne skutečnou DB.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-9740d2340863607f"></a>
### `cas_probuzeni`

**ID:** `SYMBOL-9740d2340863607f` · **Umístění:** `backend/routers/export_report.py:2202`

```python
cas_probuzeni(db, user_id: int, den)
```

Jednodenní kompatibilní obal vrátí probuzení z rozsahového načítání.

**Vstupy, výsledek, účinky a meze:** Await casy_probuzeni s totožným začátkem a koncem dne, pak .get(den). Vrací vědomý čas nebo None. Nemá vlastní náhradní postup a chyba načítání se šíří. Není druhým nezávislým senzorem probuzení.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-575a8f98553d74e4"></a>
### `_aware_utc`

**ID:** `SYMBOL-575a8f98553d74e4` · **Umístění:** `backend/routers/export_report.py:2208`

```python
_aware_utc(ts: datetime) -> datetime
```

Normalizuje naivní čas označením UTC pro ranní analytické helpery.

**Vstupy, výsledek, účinky a meze:** Při ts.tzinfo is None vrátí kopii s timezone.utc, jinak původní objekt. Přes název nepřevádí již vědomý čas do UTC; zachová i jinou zónu. None není podporované, odfiltruje ho volající. Označení naivního času předpokládá, že jeho číselné hodiny již patřily UTC.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-d4a619f9c54a952f"></a>
### `ranni_vzestup`

**ID:** `SYMBOL-d4a619f9c54a952f` · **Umístění:** `backend/routers/export_report.py:2212`

```python
ranni_vzestup(cgm_rows: list, udalosti: list, probuzeni: dict | None=None, hypo_zacatky: list | None=None) -> dict
```

Popíše rozdíl krajních glykémií ranního okna a dostupnost jednotlivých dnů. Hlavní builder používá výsledek také pro navazující souvislosti se spánkem a TAR.

**Vstupy, výsledek, účinky a meze:** Seskupí CGM podle místního dne; okno začíná 03:00. Při známém probuzení později než 03 končí min(probuzení,10:00) a jakákoli společná událost jídlo/rychlá dávka/záchrana před koncem den vyřadí. Bez takového probuzení končí první událostí před 07:00, jinak 07:00. Vyloučí zaznamenané ZAČÁTKY hypo v [00:00,04:00), okno kratší 120 min a chybějící data v první/poslední 15min části. Hodnota kraje je obyčejný průměr bodů, ne časově vážená. Nevyžaduje pokrytí celého okna ani počet více bodů na kraji. Denní rozdíly nejprve zaokrouhlí na 2 místa, pak počítá medián/min/max; detected vyžaduje nejméně 3 dny a medián >1,5. Vrací také počty koncových pravidel, důvody vyřazení, po_dnech a kompatibilní avg_rise/baseline/dawn_avg s náhradními nulami. baseline a dawn_avg jsou samostatné mediány krajů, jejich rozdíl nemusí být median rozdílů. Doplňkový od_probuzeni měří k první události SPOLEČNÉHO seznamu před 13:00 a alespoň 30 min po probuzení, ne nutně k jídlu navzdory HTML popisku. Jde o popis dat a projektový příznak, ne diagnózu; nevyloučí překryv epizody začínající mimo výše uvedené startové okno.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-b0e6c17481229201"></a>
### `ranni_vzestup._prumer`

**ID:** `SYMBOL-b0e6c17481229201` · **Umístění:** `backend/routers/export_report.py:2238`

```python
_prumer(body, od, do)
```

Spočítá obyčejný bodový průměr vybraného krajního úseku ranního nebo následného okna.

**Vstupy, výsledek, účinky a meze:** Z párového seznamu čas/hodnota vezme od≤čas<do a vrátí sum/počet, bez bodů None. Interval je polootevřený, jeden bod stačí. Nemá časové váhy, početní minimum, interpolaci ani kontrolu děr mezi měřeními. Používá jej výhradně vnější ranní helper nad již převedenými float hodnotami.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

<a id="symbol-912c79e1eace94bb"></a>
### `detect_dawn_phenomenon`

**ID:** `SYMBOL-912c79e1eace94bb` · **Umístění:** `backend/routers/export_report.py:2313`

```python
detect_dawn_phenomenon(readings: list) -> dict
```

Ponechaný starší časový helper porovná průměry místních oken 02–04 a 04–08. Současný hlavní report jej pro ranní vzestup nepoužívá; zůstává v testu časové zóny a starším ověřovacím skriptu.

**Vstupy, výsledek, účinky a meze:** Přebírá řádky, třídění nepotřebuje. Podle to_local hodiny oddělí základ 02≤h<04 a dawn 04≤h<08, zprůměruje všechny body napříč dny. Bez obou skupin vrátí False a nulové kompatibilní hodnoty. Jinak detected je nezaokrouhlený rozdíl>1,5 a čísla na 2 místa. Neřeší jídla, dávky, záchranu, probuzení, časové váhy či noční hypo. Není správnou náhradou současného ranni_vzestup.

**Souvislosti:** [Oura a ranní datový průchod](../../technika/report-oura-a-rano.md), [primární výklad korelací](../../medicina/report-souvislosti.md), [Oura](../../uzivatel/oura.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-oura-rano-20261023).

