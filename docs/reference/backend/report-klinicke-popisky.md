# Klinické vysvětlivky reportu — reference

[Reference](../README.md) · [Význam a zdroje](../../medicina/report-klinicke-popisky.md)

9 původních helperů a 85 kontrol, včetně vybraných původních podmínek volajícího pro pediatrii a zaokrouhlení BMI. Celý renderer a klinické výpočty zde nejsou vykonané.

Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.

## Modul `backend/routers/report_html.py`

<a id="symbol-6f2f28cbb293681d"></a>
### `_bmi_kategorie_d88`

**ID:** `SYMBOL-6f2f28cbb293681d` · **Umístění:** `backend/routers/report_html.py:2505`

```python
_bmi_kategorie_d88(bmi) -> str
```

Vybere textovou kategorii BMI pro dospělé bez hodnotící barvy.

**Vstupy, výsledek, účinky a meze:** Zkusí float(bmi), při TypeError/ValueError vrátí prázdno. Pod 18,5 podvaha(WHO), od 30 obezita(WHO), jinak od 25 nadvaha(WHO); interval 18,5 až<25 bez štítku. Jednotka BMI je kg/m². Citaci připojuje volající. Helper sám nezná věk, ale dvě aktivní volající větve štítek u pediatrie skryjí. Hlavička nejprve vypočte a zaokrouhlí BMI na desetinu; kategorii tedy určuje ze zaokrouhleného čísla. Záporný/boolean vstup nepovažuje za chybu, NaN nedá žádný štítek; nejde o úplnou validaci antropometrie. Smysl prázdného textu závisí na znalosti vstupu.

**Souvislosti:** [Klinické vysvětlivky](../../medicina/report-klinicke-popisky.md), [ISF](../../medicina/isf.md), [AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-klinicke-popisky).

<a id="symbol-468b7739eea9a4db"></a>
### `hba1c_cil_veta_d88`

**ID:** `SYMBOL-468b7739eea9a4db` · **Umístění:** `backend/routers/report_html.py:2522`

```python
hba1c_cil_veta_d88(senior: bool) -> str
```

Vloží do reportu obecné vysvětlení HbA1c s odpovídající citací.

**Vstupy, výsledek, účinky a meze:** Při senior=False text <7 % pro mnoho dospělých s LX5-01; při pravdivém senior text pro zdravé starší osoby <7,0–7,5 % a složitější stav <8,0 % s L4-21. Přebírá pevné konstanty a jazyk čísel, žádnou aktuální laboratorní hodnotu neporovnává. Samotný helper neblokuje dětský věk; aktuální volající vyžaduje dostupné HbA1c a nepediatrickou skupinu. Starý docstring zmiňující pediatrii nepředstavuje současnou dostupnost. Nejde o individuální výběr léčebného cíle. Běžný kontext LX5-01 je pro většinu netěhotných dospělých s diabetem. Volající zde ověřuje příznak available, count alespoň 1 a věkovou skupinu odlišnou od přesné pediatrie; těhotenství ani osobní použitelnost nevyhodnocuje. Chybějící věk může vést do dospělé větve, takže samotná přítomnost věty populaci nepotvrzuje.

**Souvislosti:** [Klinické vysvětlivky](../../medicina/report-klinicke-popisky.md), [ISF](../../medicina/isf.md), [AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-klinicke-popisky).

<a id="symbol-90a18485d09c02c7"></a>
### `hba1c_cara_d88`

**ID:** `SYMBOL-90a18485d09c02c7` · **Umístění:** `backend/routers/report_html.py:2538`

```python
hba1c_cara_d88(senior: bool) -> tuple[float, str]
```

Vrátí číselnou úroveň a popisek orientační čáry grafu HbA1c.

**Vstupy, výsledek, účinky a meze:** Výstup tuple(float,text): běžně 7 a <7 %(ADA), pro senior 7,5 a <7,5 %(ADA 2026,65+). Volba je z horního konce pevné dvojice, nikoli podle zdravotního stavu. Číslo seniora používá kontextový desetinný oddělovač. Volající může helper vypočítat i pro pediatrii, ale výslednou anotaci pak nevloží. Čára je neutrální; samotné překročení této helperem vrácené hodnoty nestanoví diagnózu ani novou dávku. Plátno trendu se připraví jen při dostupném HbA1c a alespoň dvou položkách readings; renderer anotaci připouští jen mimo přesnou skupinu pediatrie. Obecný dospělý kontext LX5-01 je vymezen většinou netěhotných dospělých s diabetem, těhotenství se zde neověřuje. Seniorská hodnota vychází ze samostatného kontextu L4-21, nikoli z osobního klinického posouzení.

**Souvislosti:** [Klinické vysvětlivky](../../medicina/report-klinicke-popisky.md), [ISF](../../medicina/isf.md), [AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-klinicke-popisky).

<a id="symbol-3ee3dfb070adb2ef"></a>
### `ppg_ada_veta_d88`

**ID:** `SYMBOL-3ee3dfb070adb2ef` · **Umístění:** `backend/routers/report_html.py:2547`

```python
ppg_ada_veta_d88() -> str
```

Vysvětlí rozdíl kapilárního doporučení a zobrazené CGM hodnoty po jídle.

**Vstupy, výsledek, účinky a meze:** Bez argumentů složí text z okna 1–2 h od začátku jídla a hranice<10,0 mmol/L, připojí LX5-01 a výslovně označí CGM jako přibližné srovnání. Nevybírá čas měření, nepočítá PPG ani netvrdí ekvivalenci krve a intersticiální tekutiny. Výstup používá jazykový formatter čísla; celý překlad je navazující vrstva. Aktuální volající text potlačuje u pediatrie. Samotná datová PPG sekce navíc vyžaduje meal_count_analyzed alespoň 3; její fallback bez těchto dat ADA větu nevkládá. Populace LX5-01 je většina netěhotných dospělých s diabetem. Tato větev těhotenství neověřuje a nepediatrická skupina ani počet jídel nepotvrzují individuální použitelnost srovnání.

**Souvislosti:** [Klinické vysvětlivky](../../medicina/report-klinicke-popisky.md), [ISF](../../medicina/isf.md), [AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-klinicke-popisky).

<a id="symbol-95a1804a8b3929f4"></a>
### `tk_cil_veta_d88`

**ID:** `SYMBOL-95a1804a8b3929f4` · **Umístění:** `backend/routers/report_html.py:2558`

```python
tk_cil_veta_d88() -> str
```

Vloží vysvětlení cíle tlaku při léčbě hypertenze u diabetu.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrátí <130/80 mmHg, podmínku bezpečného dosažení a citaci LX5-02. Je to léčebný kontext, nikoli klasifikace aktuálního měření nebo pokyn zahájit léčbu. Aktuální nepediatrická brána je mimo helper; podkladová klasifikace tlaku může dál existovat v datovém exportu, aniž ji tato věta vypisuje. Nevytváří diagnostickou či hodnotící barvu.

**Souvislosti:** [Klinické vysvětlivky](../../medicina/report-klinicke-popisky.md), [ISF](../../medicina/isf.md), [AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-klinicke-popisky).

<a id="symbol-2db7043a3c87bffb"></a>
### `spanek_aasm_veta_d88`

**ID:** `SYMBOL-2db7043a3c87bffb` · **Umístění:** `backend/routers/report_html.py:2566`

```python
spanek_aasm_veta_d88() -> str
```

Vloží obecnou větu o délce spánku dospělých.

**Vstupy, výsledek, účinky a meze:** Použije konstantu 7 a text 7 a více hodin s LX5-04. Žádná horní hranice ani srovnání individuálního měření, kvality spánku nebo hodinkového skóre. Pediatrický report větu potlačuje ve volajícím. Citovaný zdroj mluví o pravidelném nočním spánku a individuální variabilitě potřeb; výstup helperu je zkrácený popisek, ne kompletní posouzení.

**Souvislosti:** [Klinické vysvětlivky](../../medicina/report-klinicke-popisky.md), [ISF](../../medicina/isf.md), [AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-klinicke-popisky).

<a id="symbol-1158f687eb5ed43a"></a>
### `auc_pasma_text_d74`

**ID:** `SYMBOL-1158f687eb5ed43a` · **Umístění:** `backend/routers/report_html.py:2807`

```python
auc_pasma_text_d74() -> str
```

Vypíše číselná pásma odezvy jídla bez kvalitativního hodnocení.

**Vstupy, výsledek, účinky a meze:** Z pevné dvojice AUC_PASMA_D74=(200,500) sestaví HTML <200 /200–500/>500. Funkce nemá argument a neurčuje do kterého pásma jídlo patří. Nepřidává jednotku, citaci ani barvu; jednotku a způsob výpočtu musí dodat konkrétní AUC karta a tabulka. Tyto hranice jsou vlastní popisná pásma, ne doporučené cíle léčby či označení dobré/špatné jídlo.

**Souvislosti:** [Klinické vysvětlivky](../../medicina/report-klinicke-popisky.md), [ISF](../../medicina/isf.md), [AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-klinicke-popisky).

<a id="symbol-d916b28e3b6d22b1"></a>
### `bazal_podil_veta_d66`

**ID:** `SYMBOL-d916b28e3b6d22b1` · **Umístění:** `backend/routers/report_html.py:2942`

```python
bazal_podil_veta_d66(podil) -> str
```

Vypíše dodaný procentní podíl bazálu vedle citovaného obecného kontextu.

**Vstupy, výsledek, účinky a meze:** float(podil) formátuje na celé procento, potom vloží pevné 30–50 % z BAZAL_PODIL_ADA_D66 a L1-18. Podil je už procento, nikoli poměr 0–1; helper nedělí bazál TDD a nevybírá inzuliny. Python formátování půlky může zaokrouhlit k sudému celému číslu. Nevydává verdikt normální/vysoký ani nepřidává hodnotící barvu. None vyvolá TypeError. Citovaný kontext je dospělý DM1, nikoli vlastní spouštěcí prahy karet projektu.

**Souvislosti:** [Klinické vysvětlivky](../../medicina/report-klinicke-popisky.md), [ISF](../../medicina/isf.md), [AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-klinicke-popisky).

<a id="symbol-0b9ec9ff6e3a4b01"></a>
### `isf_vysvetleni_b243`

**ID:** `SYMBOL-0b9ec9ff6e3a4b01` · **Umístění:** `backend/routers/report_html.py:2985`

```python
isf_vysvetleni_b243() -> str
```

Vytvoří stručný popis výpočtu ISF ze skutečných konstant společné služby.

**Vstupy, výsledek, účinky a meze:** Líně načte services.isf_service a vypíše okno 3 h, předchozí jídlo alespoň 3 h nebo 5 h při pizza efektu, bez jídla a rescue během okna, CGM pokrytí 80 %, jeden senzor, medián 90 dní a minima 5/10 korekcí. Český zdrojový řetězec říká „opravdu zapůsobil“; popsaný jmenovatel je přitom modelovaný účinek v U z insulin_acted_in_window, nikoli naměřený fyziologický účinek ani samotná částka jedné dávky. Nevypočítává estimator, neprovádí SQL a nevypisuje všechny guardy služby; zejména podmínka předchozích rescue je ve službě širší než stručný text. _build_html sestaví _isf_se před větvemi. Když adv.isf_odhad není slovník, fallbacková sekce jej zahrne; když je slovník včetně prázdného, pozdější větev _isf_od is not None sekci přepíše bez _isf_se. Finální šablona vloží výsledné _isf_section_html. Samotné volání helperu proto neprokazuje finální viditelnost. Úplný výklad modelu, jednotek a použitelnosti zůstává v kartě ISF; žádný nový celý renderer nebo výpočet zde neběžel.

**Souvislosti:** [Klinické vysvětlivky](../../medicina/report-klinicke-popisky.md), [ISF](../../medicina/isf.md), [AUC](../../medicina/auc-odezva-jidla.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-klinicke-popisky).
