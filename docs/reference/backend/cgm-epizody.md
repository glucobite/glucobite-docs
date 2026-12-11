# Jádro rozpoznávání CGM epizod

[Reference](../README.md) · [Matematická karta](../../medicina/epizody.md) · [Časová knihovna](glykemicka-knihovna.md)

Vlastník: backend a report. Celý modul:16 symbolů,59 izolovaných kontrol. [Platnost](../../zmeny/vydani.md).

## Modul `backend/services/cgm_epizody.py`

<a id="symbol-8a66d4b3d7bcf074"></a>
### `_serad`

**ID:** `SYMBOL-8a66d4b3d7bcf074` · **Umístění:** `backend/services/cgm_epizody.py:74`

```python
_serad(readings) -> list
```

Připraví časové pořadí měření pro všechny epizodové funkce.

**Vstupy, výsledek, účinky a meze:** Z iterable vynechá řádky bez atributu timestamp/value nebo s None; zbytek stabilně seřadí podle času. Duplicitní časy ani různé zdroje neodstraní, kvalitu a fyziologický rozsah nefiltruje. Neprovádí převod pásma; smíšené naivní/vědomé časy mohou vyhodit TypeError. Vrací nový list se stejnými objekty, který určuje význam i_od/i_do.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-493a9b48452e3351"></a>
### `_serad.lambda#1`

**ID:** `SYMBOL-493a9b48452e3351` · **Umístění:** `backend/services/cgm_epizody.py:78`

```python
lambda r
```

Určí časový klíč stabilního řazení.

**Vstupy, výsledek, účinky a meze:** Vrací r.timestamp. Při shodném čase zůstává vstupní pořadí, což je důležité pro první nenulově vážený bod i pro stavové přechody duplicit.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-f3eee0c9b6efefc8"></a>
### `_behy`

**ID:** `SYMBOL-f3eee0c9b6efefc8` · **Umístění:** `backend/services/cgm_epizody.py:81`

```python
_behy(rows: list, vahy: list, za_hranici) -> list
```

Vyhledá potvrzené epizody nad seřazenými řádky a jejich vahami.

**Vstupy, výsledek, účinky a meze:** Rows, stejně dlouhé váhy v minutách a predikát za_hranici. Kandidát sbírá váhy souvislých bodů za hranicí, od 15 min se změní v epizodu se začátkem u prvního kandidáta. Během epizody další odchylka posune konec a vynuluje návrat; normální body sbírají návrat a od 15 min ji uzavřou pozorovaně. Mezera >16 min nejprve nepozorovaně uzavře běh a zruší kandidáta, potom zpracuje nový bod. Na konci řady uzavře otevřený běh nepozorovaně a data_skoncila_v_epizode nastaví podle navrat_w==0. Nulově vážené body stále mění stav. Bez vlastního ověření pořadí, délky vah či kladnosti.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-cccd17f14203825f"></a>
### `_behy._uzavri`

**ID:** `SYMBOL-cccd17f14203825f` · **Umístění:** `backend/services/cgm_epizody.py:95`

```python
_uzavri(pozorovan: bool) -> None
```

Zapíše uzavřený běh se skutečným rozsahem zahrnutých indexů.

**Vstupy, výsledek, účinky a meze:** Používá ep_od/ep_do z okolního stavu, sečte váhy včetně obou konců a krátkých návratů mezi nimi. Závěrečný potvrzující návrat už je mimo ep_do a do trvání nevstoupí. Přidá do lokálního out mapu i_od/i_do/trvani_min/konec_pozorovan. Samotný příznak konce řady doplňuje až volající větev. Žádný vnější zápis.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-74180afdbef3f019"></a>
### `_vystup`

**ID:** `SYMBOL-74180afdbef3f019` · **Umístění:** `backend/services/cgm_epizody.py:138`

```python
_vystup(rows: list, beh: dict, typ: str, uroven: int, prodlouzena: bool) -> dict
```

Převede indexový běh na čtenářský výsledek epizody.

**Vstupy, výsledek, účinky a meze:** Vezme řez rows[i_od:i_do+1], z něj min/max včetně krátkých normálních návratů. Časy jsou první a poslední zahrnutý bod, trvání round1 ze součtu vah. Typ, úroveň a prodloužení dostává od volajícího. Přenáší konec_pozorovan, indexy a bool příznaku data_skoncila s defaultem False. Neověřuje indexy ani neprázdný řez; nesprávný vnitřní kontrakt může vyhodit. Vrácený konec není čas potvrzení zotavení.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-cc9e655d571e003e"></a>
### `_ma_uroven2`

**ID:** `SYMBOL-cc9e655d571e003e` · **Umístění:** `backend/services/cgm_epizody.py:159`

```python
_ma_uroven2(beh: dict, behy_l2: list) -> bool
```

Určí, zda obecná epizoda obsahuje začátek potvrzeného běhu přísnější úrovně.

**Vstupy, výsledek, účinky a meze:** Vrací any(parent.i_od<=child.i_od<=parent.i_do). Nevyžaduje, aby i_do přísnějšího běhu ležel uvnitř rodiče; používá se nad běhy stejné seřazené řady. Nekontroluje číselné uspořádání uživatelem předaných prahů.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-200cae3c37c80276"></a>
### `epizody_hypo`

**ID:** `SYMBOL-200cae3c37c80276` · **Umístění:** `backend/services/cgm_epizody.py:163`

```python
epizody_hypo(readings, hranice: float=HYPO_HRANICE, hranice_l2: float=HYPO_L2_HRANICE) -> list
```

Vytvoří obecné hypo epizody a jejich úroveň.

**Vstupy, výsledek, účinky a meze:** Seřadí vstup, prázdný vrátí [], spočítá původní časové váhy bez ořezu oknem. Dva průchody _behy pro v<hranice (výchozí3.9) a v<hranice_l2 (3.0). Každý obecný běh dostane úroveň2, pokud uvnitř začíná potvrzený přísnější běh. Prodloužené při nezahlazeném součtu vah >120 min, včetně krátkých návratů uvnitř. Žádný DB filtr nebo datová brána pokrytí; jeden izolovaný nízký bod může dostat 15min a epizodu vytvořit.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-2c8327568f992cc2"></a>
### `epizody_hypo.lambda#1`

**ID:** `SYMBOL-2c8327568f992cc2` · **Umístění:** `backend/services/cgm_epizody.py:176`

```python
lambda v
```

Porovná hodnotu s obecnou hypo hranicí.

**Vstupy, výsledek, účinky a meze:** Striktní v<hranice, takže rovnost je návrat. Zachycuje argument veřejné funkce; žádná časová nebo kvalitativní kontrola v predikátu.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-ea44a5bcd4180779"></a>
### `epizody_hypo.lambda#2`

**ID:** `SYMBOL-ea44a5bcd4180779` · **Umístění:** `backend/services/cgm_epizody.py:177`

```python
lambda v
```

Porovná hodnotu s přísnější hypo hranicí.

**Vstupy, výsledek, účinky a meze:** Striktní v<hranice_l2, výchozí 3.0 mmol/L. Samotná jedna pravdivá hodnota úroveň neurčuje, stále musí projít 15min váhovou bránou; izolovaný krajní bod ji ale může sám naplnit.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-055ced898c0de70b"></a>
### `epizody_hypo_uroven2`

**ID:** `SYMBOL-055ced898c0de70b` · **Umístění:** `backend/services/cgm_epizody.py:183`

```python
epizody_hypo_uroven2(readings) -> list
```

Vrátí samostatné události pod pevnou hranicí 3.0.

**Vstupy, výsledek, účinky a meze:** Vlastní seřazení, váhy a _behy pro pevné v<HYPO_L2_HRANICE. Výstup typ hypo a úroveň2; prodloužení opět podle celého běhu >120min. Jedna obecná epizoda může obsahovat více těchto samostatných událostí. Není ekvivalentem prostého filtrování rodičovských epizod podle uroven=2.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-d3591d7d6b9665be"></a>
### `epizody_hypo_uroven2.lambda#1`

**ID:** `SYMBOL-d3591d7d6b9665be` · **Umístění:** `backend/services/cgm_epizody.py:191`

```python
lambda v
```

Testuje pevný práh samostatných událostí úrovně 2.

**Vstupy, výsledek, účinky a meze:** V<3.0 mmol/L; rovnost se počítá do návratu. Na rozdíl od obecné funkce zde není programový parametr jiné přísnější meze.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-448c56ae80996328"></a>
### `_prodlouzene_hyper`

**ID:** `SYMBOL-448c56ae80996328` · **Umístění:** `backend/services/cgm_epizody.py:194`

```python
_prodlouzene_hyper(rows: list, vahy: list, beh: dict) -> bool
```

Hledá dostatek váženého času nad 13.9 uvnitř jedné hyper epizody.

**Vstupy, výsledek, účinky a meze:** Vybere indexy s value>pevná HYPER_L2_HRANICE. Pro každý takový bod jako začátek přičítá celé váhy dalších vybraných bodů, dokud jejich timestamp rozdíl není≥120min. Součet≥90min vrátíTrue, jinakFalse. Pravý časový kraj 120min je vyloučen; váhy krajních bodů se vůči hledanému oknu znovu neořezávají. Součet může spojit vyšší úseky přes nižší hodnoty uvnitř rodičovské epizody. Kvadratické hledání. Práh 13.9 zůstává pevný i při jiném hranice_l2 veřejné funkce.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-0a3a602c842465e5"></a>
### `epizody_hyper`

**ID:** `SYMBOL-0a3a602c842465e5` · **Umístění:** `backend/services/cgm_epizody.py:210`

```python
epizody_hyper(readings, hranice: float=HYPER_HRANICE, hranice_l2: float=HYPER_L2_HRANICE) -> list
```

Vytvoří hyper epizody podle standardní nebo osobní hranice.

**Vstupy, výsledek, účinky a meze:** Seřadí, spočítá váhy bez okna, provede _behy pro v>hranice (výchozí 10) a v>hranice_l2 (13.9). Úroveň odvozuje ze začátku přísnějšího běhu uvnitř rodiče. Prodloužení samostatnou pevnou cestou 90min nad 13.9 v úseku kratším 120min. Jiná hlavní mez slouží doplňku nad osobním cílem, nepřejmenovává standardní pravidla. Prázdné vstupy[], bez filtrů kvality/zdroje nebo validace mezí.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-ee89a2663ea26acc"></a>
### `epizody_hyper.lambda#1`

**ID:** `SYMBOL-ee89a2663ea26acc` · **Umístění:** `backend/services/cgm_epizody.py:223`

```python
lambda v
```

Porovná hodnotu s obecnou hyper hranicí.

**Vstupy, výsledek, účinky a meze:** Striktní v>hranice, výchozí 10 mmol/L. Hodnota přesně na hranici patří do návratu. Zachycuje případnou osobní horní mez z volajícího.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-f60b5af4914b7ccd"></a>
### `epizody_hyper.lambda#2`

**ID:** `SYMBOL-f60b5af4914b7ccd` · **Umístění:** `backend/services/cgm_epizody.py:224`

```python
lambda v
```

Porovná hodnotu s přísnější hyper hranicí.

**Vstupy, výsledek, účinky a meze:** Striktní v>hranice_l2, výchozí 13.9. Řídí klasifikaci úrovně 2, nikoli pevné pravidlo prodloužené hyper epizody.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

<a id="symbol-5625c2503e220db6"></a>
### `serazena_cteni`

**ID:** `SYMBOL-5625c2503e220db6` · **Umístění:** `backend/services/cgm_epizody.py:230`

```python
serazena_cteni(readings) -> list
```

Zpřístupní stejné pořadí, na které odkazují indexy epizod.

**Vstupy, výsledek, účinky a meze:** Deleguje _serad a vrací očištěný list. Report jej používá před interpretací i_od/i_do, hledáním předchozích bodů a následného zotavení. Nesmí dosazovat indexy do původní neseřazené nebo jinak filtrované řady.

**Souvislosti:** [Epizody](../../medicina/epizody.md), [časové váhy](../../medicina/cgm-a-cas.md), [statistická knihovna](glykemicka-knihovna.md), [statistiky pro uživatele](../../uzivatel/statistiky.md).

