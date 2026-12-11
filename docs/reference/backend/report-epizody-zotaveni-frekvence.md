# Reference epizod, zotavení a frekvence reportu

[Reference](../README.md) · [Modulový kontext](../../technika/report-epizody-zotaveni-frekvence.md) · [Epizodové jádro](../../medicina/epizody.md)

11 jednotlivých definic: převody hypo/L2, současné zotavení, rozložení a souhrny, denní karta, frekvence a starší kompatibilní zotavení včetně callbacků. Větev rychlosti vyžadující SciPy je ve zdroji zkontrolovaná, ale nebyla lokálně vykonaná.

## Modul `backend/routers/export_report.py`

<a id="symbol-8a277acf2233d23a"></a>
### `detect_hypo_events`

**ID:** `SYMBOL-8a277acf2233d23a` · **Umístění:** `backend/routers/export_report.py:1547`

```python
detect_hypo_events(readings: list, threshold: float=3.9, min_dur: int=15) -> list
```

Převede společné hypoglykemické epizody do polí reportu, doplní místní začátek, noční zařazení, dostupnost konce, rychlost předchozího poklesu a současnou dobu zotavení. Používá jej hlavní report, přehledy bloků a další analýzy.

**Vstupy, výsledek, účinky a meze:** Nejprve seřadí a očistí řádky společným cgm_epizody.serazena_cteni, pak deleguje epizody na epizody_hypo s předaným threshold, výchozí 3,9 mmol/L. min_dur je kompatibilní neúčinný parametr: trvání řídí společné jádro. Převádí začátek/konec naISO, trvání na celé minuty, nadir na dvě místa; level a pozorovatelnost převezme. Hodinu/datum/noční příznaky odvodí v zóně reportu; přes půlnoc patří začátku. Zotavení deleguje na zotaveni_min_b206. Rychlost použije až 4 poslední předchozí body na/nad threshold, pouze do 20 min před začátkem. Při 2 bodech vezme přímý sklon, při 3+SciPy Savitzky-Golay window 3/poly 2 a sklon posledních 2 výstupů; při nedostatečném/stejném čase zůstane None. Zařazení rapid≤−0,1,moderate≤−0,055,jinak slow se porovnává před zaokrouhlením sklonu na 3 místa. Větev SciPy byla pouze přečtená, lokálně nevykonaná. Nejde o alarm nebo doporučení léčby; výjimky závislostí se neodchytávají.

**Souvislosti:** [Reportové epizody a souhrny](../../technika/report-epizody-zotaveni-frekvence.md), [společné jádro](../../medicina/epizody.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [ověření a hranice](../../vyvoj/overeni-dokumentace.md#overeni-report-epizody-20261023).

<a id="symbol-5da2e7c58d17e232"></a>
### `detect_hypo_events_uroven2`

**ID:** `SYMBOL-5da2e7c58d17e232` · **Umístění:** `backend/routers/export_report.py:1630`

```python
detect_hypo_events_uroven2(readings: list) -> list
```

Vytvoří samostatný reportový seznam událostí pod 3,0 mmol/L ze společného epizodového jádra. Tento počet je odlišný od počtu rodičovských epizod pod 3,9, které jen obsahují úroveň 2.

**Vstupy, výsledek, účinky a meze:** Přebírá libovolně seřazené řádky, očistí je společným helperem a zavolá epizody_hypo_uroven2. Vrací start/start_local/start_date_local,end,duration_min,nadir,level=2,hour,nocturnal,pozdni_vecer,pres_pulnoc,konec_pozorovan,ongoing_at_data_end,prodlouzena. Nemá vlastní rychlost poklesu ani zotavení. Hodnoty v mmol/L, délky v minutách; místní zařazení je podle začátku. Nepočítá krátké jednotlivé podprahové body vlastním novým pravidlem, přebírá i časovou podporu krajů společného jádra. Chyby řádků a časů se šíří.

**Souvislosti:** [Reportové epizody a souhrny](../../technika/report-epizody-zotaveni-frekvence.md), [společné jádro](../../medicina/epizody.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [ověření a hranice](../../vyvoj/overeni-dokumentace.md#overeni-report-epizody-20261023).

<a id="symbol-14f675572fd0ee5e"></a>
### `zotaveni_min_b206`

**ID:** `SYMBOL-14f675572fd0ee5e` · **Umístění:** `backend/routers/export_report.py:1668`

```python
zotaveni_min_b206(rows: list, ep: dict) -> int | None
```

Přečte dobu od začátku epizody do prvního bodu jejího potvrzeného návratu. Je současným zdrojem pole zotaveni_min pro reportové souhrny.

**Vstupy, výsledek, účinky a meze:** Bez pravdivého konec_pozorovan vrátí None. V témže očištěném a seřazeném seznamu, ke kterému patří indexy epizody, vezme řádek i_do+1; není-li, také None. Vrátí round((čas tohoto řádku−zacatek)/minuta). Nečeká znovu na třetí potvrzující bod: to, že návrat trval dost dlouho, už potvrdilo jádro. Délku nezačíná nadirem a nevychází ze součtu nízkých vah. Indexy a zacatek nevaliduje; nekonzistentní nosič může vyhodit nebo ukázat jiný čas. Round je celočíselné zaokrouhlení Pythonu včetně půlek k sudému.

**Souvislosti:** [Reportové epizody a souhrny](../../technika/report-epizody-zotaveni-frekvence.md), [společné jádro](../../medicina/epizody.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [ověření a hranice](../../vyvoj/overeni-dokumentace.md#overeni-report-epizody-20261023).

<a id="symbol-b273bee9f480e1c7"></a>
### `rozlozeni_zotaveni_b206`

**ID:** `SYMBOL-b273bee9f480e1c7` · **Umístění:** `backend/routers/export_report.py:1695`

```python
rozlozeni_zotaveni_b206(events: list) -> dict
```

Rozdělí známé doby zotavení do popisných pásem a zvlášť zachová epizody bez pozorovaného konce i starší neznámé vstupy. Volá jej souhrn a záložní cesta HTML.

**Vstupy, výsledek, účinky a meze:** Vrací počty 0_15,16_30,31_60,nad_60 plus s_koncem,bez_konce,nezname. Známé zotaveni_min má přednost a započte se do prvního pásma s horní mezí 15/30/60 včetně; jinak nad 60. Bez hodnoty jde konec_pozorovan is False do bez_konce, ostatní do nezname. Nedict položky ignoruje, None/[]dá nulové počty. Nevaliduje záporné/rozporuplné hodnoty: známé 0 i hodnota proti příznakuFalse se započte jako známá. Vlastní pravidlo léčby nebo hodnocení rychlosti neobsahuje.

**Souvislosti:** [Reportové epizody a souhrny](../../technika/report-epizody-zotaveni-frekvence.md), [společné jádro](../../medicina/epizody.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [ověření a hranice](../../vyvoj/overeni-dokumentace.md#overeni-report-epizody-20261023).

<a id="symbol-89456e72b56aa9b7"></a>
### `statistika_zotaveni_d1`

**ID:** `SYMBOL-89456e72b56aa9b7` · **Umístění:** `backend/routers/export_report.py:1724`

```python
statistika_zotaveni_d1(events: list) -> dict
```

Sestaví průměr, maximum a dostupnost současného zotavení z jedné definice B20.6. Je výstupem advanced.hypo_recovery_stats a záložním přepočtem staršího HTML payloadu.

**Vstupy, výsledek, účinky a meze:** Použije jen dict položky s nechybějícím zotaveni_min; známá 0 je zahrnutá. Průměr zaokrouhlí na 1 místo, maximum ponechá v původní přesnosti; bez hodnot jsou obě None. Přidá zotaveni_definice=b206 a celé rozložení včetně s_koncem/bez_konce/nezname. slow_recoveries počítá přísně nad 45 min jen jako kompatibilní datové pole, nynější souhrnný report ho nečte jako hodnoticí pravidlo. Staré recovery_time_min nikdy nenahrazuje nové zotaveni_min. Vstupní číselné typy nepřevádí ani neopravuje.

**Souvislosti:** [Reportové epizody a souhrny](../../technika/report-epizody-zotaveni-frekvence.md), [společné jádro](../../medicina/epizody.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [ověření a hranice](../../vyvoj/overeni-dokumentace.md#overeni-report-epizody-20261023).

<a id="symbol-bf12f79f3c59b53b"></a>
### `_denni_karta_hypo`

**ID:** `SYMBOL-bf12f79f3c59b53b` · **Umístění:** `backend/routers/export_report.py:1750`

```python
_denni_karta_hypo(epizody_dne: list, hodnoty_dne: list) -> dict
```

Určí tři příznaky denní karty z událostí přiřazených dni a ze samotných glykémií. Používá se při skládání denních profilů reportu.

**Vstupy, výsledek, účinky a meze:** has_hypo je pravdivost seznamu epizod dne; has_severe_hypo vyžaduje některý číselný level==2. low_without_episode je True jen bez epizody a při alespoň jedné hodnotě přísně pod 3,9. Samotné jednotlivé měření pod 3,0 nenastaví severe, pokud jej jádro neuznalo jako epizodu. Funkce nevybírá datum ani nepřiděluje přes-půlnoční události: dostává již zvolený seznam podle začátku. None na místě iterovatelného seznamu či nečíselná hodnota mohou vyhodit; nedělá vlastní dostupnost CGM.

**Souvislosti:** [Reportové epizody a souhrny](../../technika/report-epizody-zotaveni-frekvence.md), [společné jádro](../../medicina/epizody.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [ověření a hranice](../../vyvoj/overeni-dokumentace.md#overeni-report-epizody-20261023).

<a id="symbol-3146307351a62453"></a>
### `hypo_frekvence_malo_dat`

**ID:** `SYMBOL-3146307351a62453` · **Umístění:** `backend/routers/export_report.py:1789`

```python
hypo_frekvence_malo_dat(measured_hours: float | None, pokryti_pct: float | None) -> bool
```

Společně určí, zda je podklad pro počet událostí za týden měření příliš malý. Používají ji výpočet i kompatibilní větev HTML.

**Vstupy, výsledek, účinky a meze:** Po převodu float(measured_hours or 0) a float(pokryti_pct or 0) vrátí True při hodinách<72 NEBO pokrytí<20%. Obě rovnosti tedy projdou. Jde o současnou implementační bránu, nikoli nově ověřený klinický cíl událostí za týden. Nevaliduje konečnost a fyzikální rozsah libovolného přímého vstupu; nečíselný text vyhodí. O počtu příhod nebo jejich úrovni sám nerozhoduje.

**Souvislosti:** [Reportové epizody a souhrny](../../technika/report-epizody-zotaveni-frekvence.md), [společné jádro](../../medicina/epizody.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [ověření a hranice](../../vyvoj/overeni-dokumentace.md#overeni-report-epizody-20261023).

<a id="symbol-5431e3bf56fc6a2c"></a>
### `hypo_frekvence_za_tyden_mereni`

**ID:** `SYMBOL-5431e3bf56fc6a2c` · **Umístění:** `backend/routers/export_report.py:1798`

```python
hypo_frekvence_za_tyden_mereni(pocet: int, pocet_l2: int, days: float, pokryti_pct: float) -> dict
```

Přepočte počty všech hypo epizod a samostatných L2 událostí na týden času zastoupeného CGM. Hlavní builder výsledek používá v hypo_stats.

**Vstupy, výsledek, účinky a meze:** Dny a pokrytí převede nafloat s náhradní 0. Změřené týdny=days×coverage/100/7 pro kladné dny, hodiny=týdny× 168. Kladný změřený čas a splnění společných minim umožní rate_per_week=pocet/změřené týdny a l 2_rate_per_week obdobně, na 1 místo; jinak None, nikoli 0. Nulový počet při dostatku dat je naopak známá 0. orientacni je coverage<70 bez ohledu na malo_dat. Výstup nese report_weeks,measured_weeks,measured_hours,coverage_pct,orientacni,malo_dat a obě frekvence. Brány a dělení používají původní nezaokrouhlené mezihodnoty; zaokrouhlený popisek 72,0 hči 70,0%ještě nedokazuje rovnost brány. Není zde léčebný cíl nebo časová změna senzorových dat.

**Souvislosti:** [Reportové epizody a souhrny](../../technika/report-epizody-zotaveni-frekvence.md), [společné jádro](../../medicina/epizody.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [ověření a hranice](../../vyvoj/overeni-dokumentace.md#overeni-report-epizody-20261023).

<a id="symbol-d3d589d35f83e7f3"></a>
### `_add_recovery_times`

**ID:** `SYMBOL-d3d589d35f83e7f3` · **Umístění:** `backend/routers/export_report.py:1837`

```python
_add_recovery_times(events: list, readings: list) -> None
```

Dopočítá do existujících událostí starší kompatibilní zotavení od nadiru ke dvěma návratovým čtením. Aktuální hlavní report je dále uchovává v datech, ale souhrn zotavení používá zotaveni_min.

**Vstupy, výsledek, účinky a meze:** Vrací None a mění dict událostí: nejprve resetuje recovery_time_min=None,recovery_unknown_gap=False,nadir_offset_min=None, i při prázdných readings. Časy seřadí; včetně obou krajů okna [start,start+duration_min+10] najde mezi hodnotami<3,9 nejnižší, při shodě první ve stabilním pořadí. Offset nadiru je v minutách od start na 1 místo. Za jeho časem skenuje až do dvou po sobě jdoucích bodů≥4,0; čas bere do DRUHÉHO, v celých minutách. Stejný čas nadiru přeskočí celý. Mezera přísně nad 20 min vyhledávání zastaví s unknown_gap=True; rovnost se nepovažuje za výpadek. Bez dvou návratů zůstává None, ale ne vždy gap=True. Neomezuje dopředný sken koncem původní události. Zachová pole současného zotavení; neplatné ISO či hodnoty mohou vyhodit po částečné inicializaci událostí.

**Souvislosti:** [Reportové epizody a souhrny](../../technika/report-epizody-zotaveni-frekvence.md), [společné jádro](../../medicina/epizody.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [ověření a hranice](../../vyvoj/overeni-dokumentace.md#overeni-report-epizody-20261023).

<a id="symbol-58e63cb63227351f"></a>
### `_add_recovery_times.lambda#1`

**ID:** `SYMBOL-58e63cb63227351f` · **Umístění:** `backend/routers/export_report.py:1859`

```python
lambda r
```

Řadicí callback připraví vzestupnou časovou osu měření pro kompatibilní výpočet zotavení.

**Vstupy, výsledek, účinky a meze:** Vrací r.timestamp pro sorted. Vstupní seznam sám nemění; zachová stabilní pořadí duplicit. Nemá vlastní vyloučení kvality, kalibrací, jiných senzorů nebo chybných časů. Je závislostí indexového bisect vyhledávání, nikoli nové rozhodovací pravidlo pro hlavní zotavení.

**Souvislosti:** [Reportové epizody a souhrny](../../technika/report-epizody-zotaveni-frekvence.md), [společné jádro](../../medicina/epizody.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [ověření a hranice](../../vyvoj/overeni-dokumentace.md#overeni-report-epizody-20261023).

<a id="symbol-8af3c8d1db2f50d0"></a>
### `_add_recovery_times.lambda#2`

**ID:** `SYMBOL-8af3c8d1db2f50d0` · **Umístění:** `backend/routers/export_report.py:1883`

```python
lambda r
```

Hodnotový callback vybere první nejnižší bod uvnitř kompatibilního okna události.

**Vstupy, výsledek, účinky a meze:** Vrací r.value pro min nad předem vybranými body<3,9. Při shodě hodnot zůstane první bod stabilně seřazené časové řady. Výběr nadiru slouží pouze starší recovery_time_min a nadir_offset_min; současné zotaveni_min se v tomto helperu nepřepočítává.

**Souvislosti:** [Reportové epizody a souhrny](../../technika/report-epizody-zotaveni-frekvence.md), [společné jádro](../../medicina/epizody.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [ověření a hranice](../../vyvoj/overeni-dokumentace.md#overeni-report-epizody-20261023).

