# Společná knihovna glykemických statistik

[Reference](../README.md) · [Vzorce](../../medicina/statistiky.md) · [Časové vstupy](../../medicina/cgm-a-cas.md)

Vlastník: backend a statistický report. Všech 24 symbolů společné knihovny bylo 29. října 2026 znovu ručně porovnáno s celým aktuálním modulem, včetně kontextu převodu 18,0. Historické dokumentační ověření se 165 izolovanými kontrolami s hodinkovým oknem dokládá tehdejší variantu; současná revize je pouze statická a není novým vykonáním knihovny. [Platnost](../../zmeny/vydani.md).

## Modul `backend/services/glucose_stats.py`

<a id="symbol-4233d6030809afa8"></a>
### `mmol_to_mgdl`

**ID:** `SYMBOL-4233d6030809afa8` · **Umístění:** `backend/services/glucose_stats.py:42`

```python
mmol_to_mgdl(mmol: float) -> float
```

Převede statistickou hodnotu z mmol/L na mg/dL.

**Vstupy, výsledek, účinky a meze:** Násobí sdílenou konstantou `MGDL_PER_MMOL = 18.0`, bez zaokrouhlení a bez vlastní validace fyziologického rozsahu či konečnosti. Například 4 mmol/L → 72 mg/dL. GMI používá tuto funkci; rizikové transformace používají tutéž konstantu. Samostatné výzkumné nástroje mají vlastní převod a jednotlivé vstupní adaptéry vlastní zaokrouhlení.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-19f176d2cde89553"></a>
### `mgdl_to_mmol`

**ID:** `SYMBOL-19f176d2cde89553` · **Umístění:** `backend/services/glucose_stats.py:46`

```python
mgdl_to_mmol(mgdl: float) -> float
```

Převede mg/dL do kanonické jednotky knihovny.

**Vstupy, výsledek, účinky a meze:** Dělí sdílenou konstantou `MGDL_PER_MMOL = 18.0`, bez zaokrouhlení či vedlejších účinků. Funkce sama nepřidává validaci konečnosti, znaménka ani rozsahu; vstup musí mít správnou jednotku. Příklad 180 mg/dL → 10 mmol/L, 72 mg/dL → 4 mmol/L.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-a94bdb4ef96290f6"></a>
### `gmi_percent`

**ID:** `SYMBOL-a94bdb4ef96290f6` · **Umístění:** `backend/services/glucose_stats.py:54`

```python
gmi_percent(mean_mmol: float) -> float
```

Spočítá nezaokrouhlené GMI procento z průměrné glykémie.

**Vstupy, výsledek, účinky a meze:** Mean v mmol/L převede přes `mmol_to_mgdl` faktorem 18,0 na mg/dL a dosadí 3.31 + 0.02392 × mean. Nekontroluje kvalifikované dny ani neskrývá výsledek; to je samostatná brána gmi_stav. Původ rovnice a rozdíl proti laboratornímu HbA1c uvádí matematická karta.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-96316988cb81642a"></a>
### `gmi_percent_to_mmolmol`

**ID:** `SYMBOL-96316988cb81642a` · **Umístění:** `backend/services/glucose_stats.py:59`

```python
gmi_percent_to_mmolmol(gmi_pct: float) -> float
```

Převede GMI procenta pomocí IFCC vztahu používaného aplikací.

**Vstupy, výsledek, účinky a meze:** Vrací (pct − 2.15) × 10.929 bez zaokrouhlení. Není to nezávislá nová regrese vůči CGM; pořadí zaokrouhlení řeší gmi_zaokrouhlene.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-e06c9ca933addd26"></a>
### `gmi_stav`

**ID:** `SYMBOL-e06c9ca933addd26` · **Umístění:** `backend/services/glucose_stats.py:78`

```python
gmi_stav(dny_s_daty) -> str
```

Rozliší dostupnost GMI podle počtu kvalifikovaných dnů.

**Vstupy, výsledek, účinky a meze:** None nebo nejméně 14 → ok; nejméně 10 a méně 14 → orientacni; ostatní → malo_dat. None je kompatibilní historická výjimka, nikoli důkaz dostatku dat. Helper neověřuje, jak volající kvalifikované dny získal; matematická karta rozlišuje posuvné úseky a kalendářní dny reportu.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-c5c49856a0cf2923"></a>
### `gmi_zaokrouhlene`

**ID:** `SYMBOL-c5c49856a0cf2923` · **Umístění:** `backend/services/glucose_stats.py:91`

```python
gmi_zaokrouhlene(mean_mmol: float) -> tuple
```

Zajistí shodné pořadí zaokrouhlení obou zobrazených jednotek GMI.

**Vstupy, výsledek, účinky a meze:** Nejprve zavolá `gmi_percent(mean)`, který převádí vstup faktorem 18,0; jeho výsledek zaokrouhlí na jedno desetinné místo. Potom z tohoto procenta použije IFCC vztah a `round(..., 0)`. Vrací dvojici procento a mmol/mol; druhá hodnota může mít typ float s celou hodnotou. Python `round` používá svou běžnou aritmetiku. Příklad průměr 100 mg/dL → 5.7 %, 39 mmol/mol.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-19e70c7b5ccbf621"></a>
### `dny_s_daty_okna`

**ID:** `SYMBOL-19e70c7b5ccbf621` · **Umístění:** `backend/services/glucose_stats.py:101`

```python
dny_s_daty_okna(casy, od, do, min_pokryti_pct: float=70.0) -> int
```

Spočítá kvalifikované časové úseky posuvného okna pro datovou bránu.

**Vstupy, výsledek, účinky a meze:** Chybějící nebo nekladné okno → 0. Časy bez None se seřadí. Od konce do se postupuje po 24 h zpět; nejstarší neúplný úsek se hodnotí vůči vlastní délce. Binární výběr [začátek,konec) pošle do pokryti_casem a porovná procento s min_pokryti_pct, výchozí 70 včetně. Neváží dny podle délky: plně pokrytých 10 min může přidat jeden den. Pravý kraj do se nezapočte. Nevytváří místní kalendářní dny a nemá vlastní převod pásem.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-5e229a81e0d4573f"></a>
### `_typicky_pulodstup`

**ID:** `SYMBOL-5e229a81e0d4573f` · **Umístění:** `backend/services/glucose_stats.py:184`

```python
_typicky_pulodstup(unik: list) -> float
```

Najde náhradní časovou podporu bodu směrem do výpadku.

**Vstupy, výsledek, účinky a meze:** Vstup seřazených jedinečných dvojic čas/index. Z kladných mezer nejvýše 16 min vezme medián, jeho polovinu omezí shora 7.5 min. Bez takové mezery vrátí 7.5. Volá se líně z vahy_casem při prvním výpadku, kde není použitelný soused na opačné straně.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-12735b876e637780"></a>
### `vahy_casem`

**ID:** `SYMBOL-12735b876e637780` · **Umístění:** `backend/services/glucose_stats.py:199`

```python
vahy_casem(casy, okno=None) -> list
```

Přiřadí měřením časové váhy pro procenta, průměry a percentily.

**Vstupy, výsledek, účinky a meze:** Zachová počet a pořadí vstupu, None a další duplicity času dostanou 0. Body se interně seřadí, první výskyt stejného času zastupuje ostatní. Každá strana má půl odstupu, nejvýše 7.5 min; nad 16 min použije půl blízkého odstupu z druhé strany, jinak _typicky_pulodstup. Volná hrana řady má 7.5 min. Okno omezuje levou a pravou podporu zvlášť, ale nevyřazuje body mimo okno: ty musí předem odstranit volající. Návrat list minut. Bez interpolace hodnot, DB nebo klinického ověření vah.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-770de6c3647487eb"></a>
### `vahy_casem.lambda#1`

**ID:** `SYMBOL-770de6c3647487eb` · **Umístění:** `backend/services/glucose_stats.py:220`

```python
lambda i
```

Seřadí indexy známých časů bez ztráty původního pořadí výstupu.

**Vstupy, výsledek, účinky a meze:** Klíčem je casy[i]; stabilní sort zachová pořadí stejných časů. Díky tomu první duplicita dostane váhu a další nulu. Všechny časy musejí být vzájemně porovnatelné.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-ac3b37815d7ebd5d"></a>
### `pokryti_casem`

**ID:** `SYMBOL-ac3b37815d7ebd5d` · **Umístění:** `backend/services/glucose_stats.py:261`

```python
pokryti_casem(casy, okno=None) -> tuple
```

Spočítá minuty pokrytí a jejich řídkou část.

**Vstupy, výsledek, účinky a meze:** Odstraní None a duplicity času, seřadí, na straně vezme min(7.5,půl odstupu), na vnějším kraji 7.5. Odstup nejméně 10 min znamená řídkou stranu; volný kraj dědí druhou stranu, izolovaný bod je celý řídký. Okno ořezává strany, neprovádí úplný výběr vnitřních bodů. Vrací (pokryto_min,ridke_min). Po R5 nejde obecně o součet vahy_casem: výpadková náhrada zde není. Body 0/5/100/105 min dávají pokrytí 40 a řídkost 15, ale součet vah 30.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-453b1cc19feddc1b"></a>
### `nejistota_tir_body`

**ID:** `SYMBOL-453b1cc19feddc1b` · **Umístění:** `backend/services/glucose_stats.py:310`

```python
nejistota_tir_body(dny_s_daty) -> float | None
```

Vrátí tabulkový údaj nejistoty TIR podle délky podkladu.

**Vstupy, výsledek, účinky a meze:** None nebo méně 7 dnů → None. Od 7/14/30/60/90 dnů vrací 7.2/5.1/3.5/2.5/2.0 procentních bodů. Mezi mezemi se volí konzervativnější předchozí řádek, bez interpolace a bez počtu jednotlivých měření. Jde o převzatou tabulkovou interpretaci kolem TIR 70 %, ne individuálně spočítaný interval spolehlivosti každého pacienta. Odborný rozsah musí být čten s bibliografií.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-08135da605cf7a05"></a>
### `_pary_s_vahou`

**ID:** `SYMBOL-08135da605cf7a05` · **Umístění:** `backend/services/glucose_stats.py:325`

```python
_pary_s_vahou(values, vahy)
```

Sloučí hodnoty s vahami a odstraní chybějící hodnoty.

**Vstupy, výsledek, účinky a meze:** Bez vah přiřadí každé hodnotě jiné než None váhu 1.0; skutečná hodnota 0 se zachová. S vahami materializuje obě řady, při rozdílné délce ValueError, váhy převede float až u zachovaných hodnot. Záporné nebo nekonečné váhy sám nevaliduje. Používají pásma a mean_sd_cv; kladnost zpracovávají různě.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-f5cda6594e02c0e6"></a>
### `glucose_band_percentages`

**ID:** `SYMBOL-f5cda6594e02c0e6` · **Umístění:** `backend/services/glucose_stats.py:336`

```python
glucose_band_percentages(values, tir_low: float=3.9, tir_high: float=10.0, vahy=None) -> dict
```

Spočítá devět osobních a standardních glykemických pásem.

**Vstupy, výsledek, účinky a meze:** Vstup mmol/L, osobní low/high výchozí 3.9/10 a volitelné váhy. None hodnoty odpadnou; při nekladném součtu vah se použijí bodové 1, bez hodnot vrátí devět nul. TIR včetně obou osobních mezí, below pod osobní dolní, tar1 nad osobní horní; tbr1<3.9, tbr2<3.0, tar2>13.9, titr 3.9–7.8, tar_std>10, tar_std_l1>10 až 13.9 včetně. Výsledek 100×váha pásma/celková váha bez zaokrouhlení. Správný rozklad vyžaduje uspořádané meze a nezáporné platné váhy; helper je nevaliduje. Při kladném celkovém součtu ponechá i jednotlivé záporné váhy, což může vytvořit procenta mimo 0–100.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-a9a2f2ce36c7950d"></a>
### `mean_sd_cv`

**ID:** `SYMBOL-a9a2f2ce36c7950d` · **Umístění:** `backend/services/glucose_stats.py:398`

```python
mean_sd_cv(values, vahy=None) -> tuple
```

Spočítá průměr, výběrovou SD a relativní variabilitu.

**Vstupy, výsledek, účinky a meze:** Bez vah vynechá None, prázdné → (0,0,0), jediná hodnota → (v,0,0), jinak statistics.stdev a 100×SD/mean (při mean 0 CV 0). S vahami ponechá jen kladné, průměr je Σwv/Σw a jmenovatel rozptylu Σw−Σw²/Σw. Jediná kladná váha či nekladný jmenovatel → SD/CV 0. Bez kladné váhy se znovu čtou původní vstupy pro bodový fallback; jednorázové generátory tak mohou být vyčerpané a dát nuly. V obvyklých listových voláních funguje fallback z dostupných hodnot.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-fd1cc136cc4e74d1"></a>
### `glycemia_risk_index`

**ID:** `SYMBOL-fd1cc136cc4e74d1` · **Umístění:** `backend/services/glucose_stats.py:440`

```python
glycemia_risk_index(tbr1_pct: float, tbr2_pct: float, tar1_pct: float, tar2_pct: float) -> float
```

Spočítá GRI ze souhrnných standardních pásem.

**Vstupy, výsledek, účinky a meze:** Vstupy procentní body TBR1 včetně TBR2 a TAR1 včetně TAR2. Oddělí vnitřní části a vrátí min(100,3×TBR2+2.4×(TBR1−TBR2)+1.6×TAR2+0.8×(TAR1−TAR2)). Horní saturace ano, dolní ani kontrola podmnožin ne. Volající musí předat standardní TAR nad 10, ne libovolné osobní pásmo. Žádný dávkový pokyn.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-8dfc623b0b9d4177"></a>
### `gri_zone`

**ID:** `SYMBOL-8dfc623b0b9d4177` · **Umístění:** `backend/services/glucose_stats.py:452`

```python
gri_zone(gri: float) -> str
```

Zařadí číslo GRI do textového klíče barvy.

**Vstupy, výsledek, účinky a meze:** Hranice 20/40/60/80 jsou včetně pro green/yellow/orange/red; nad 80 dark_red. Číslo sám nepřepočítává a neověřuje platnost vstupu. Klinický výklad a dostupnost řeší vyšší vrstva.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-0041543ec434e3f6"></a>
### `calculate_lbgi_hbgi`

**ID:** `SYMBOL-0041543ec434e3f6` · **Umístění:** `backend/services/glucose_stats.py:470`

```python
calculate_lbgi_hbgi(values) -> tuple
```

Spočítá oddělené průměrné nízké a vysoké glykemické riziko.

**Vstupy, výsledek, účinky a meze:** Vynechá None a nekladné mg/dL odvozené násobením vstupu v mmol/L sdíleným faktorem 18,0. Transformace f=1.509×(ln(g)^1.084−5.381), r=10f²; podle znaménka f přičte do nízké/vysoké sumy. Obě dělí společným N kladných bodů, zaokrouhlí 2 místa, bez bodů vrátí nuly. Nepoužívá časové váhy. Velmi malé kladné hodnoty mimo aplikační rozsah mohou porušit reálný definiční obor a vyhodit TypeError; není to plný validátor. Součet LBGI+HBGI není ADRR.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-05b5f1736720444a"></a>
### `adrr`

**ID:** `SYMBOL-05b5f1736720444a` · **Umístění:** `backend/services/glucose_stats.py:512`

```python
adrr(rows, min_readings_per_day: int=3, tz=None) -> dict
```

Průměruje denní rozsahy nízkého a vysokého rizika.

**Vstupy, výsledek, účinky a meze:** Řádky s timestamp/value, výchozí alespoň 3 kladná čtení na den. Hodnoty mmol/L převádí před rizikovou transformací faktorem 18,0. Chybějící či nekladné hodnoty odpadnou, naivní čas je UTC; datum se určí v předané zóně nebo Praze. Denně maxima rizik obou stran, potom průměr způsobilých dnů, round 2. Kategorie podle zaokrouhleného výsledku: <20 nizke, <40 stredni, jinak vysoke. Bez dne adrr/category None a n_days 0. Nepožaduje 14 dní ani pokrytí; tato interpretační brána patří volajícímu. Není časově vážený.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-b267800cb8f60911"></a>
### `conga`

**ID:** `SYMBOL-b267800cb8f60911` · **Umístění:** `backend/services/glucose_stats.py:576`

```python
conga(rows, n_hours: int, tolerance_minutes: float=7.5, min_pairs: int=10) -> dict
```

Spočítá obecnou CONGA jako výběrovou SD rozdílů vůči nejbližšímu časovému cíli.

**Vstupy, výsledek, účinky a meze:** Seřadí řádky bez chybějícího času/hodnoty. Pro každý bod prohledá celou řadu pro cíl timestamp−n_hours, přijímá vzdálenost ≤7.5 min výchozí a vybere nejbližší. Shoda vzdáleností ponechá první v časově seřazené řadě. Pod min_pairs výchozích 10 vrací None a počet, jinak SD zaokrouhlenou 3 místa. Kvadratická časová složitost. Nevynucuje kladný horizont a min_pairs≥2; mimo běžný kontrakt může porovnat bod se sebou nebo vyhodit StatisticsError. Aktivní reportová varianta páruje jinak.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-5f632eb7263e05f8"></a>
### `conga.lambda#1`

**ID:** `SYMBOL-5f632eb7263e05f8` · **Umístění:** `backend/services/glucose_stats.py:587`

```python
lambda x
```

Seřadí párovací body podle času.

**Vstupy, výsledek, účinky a meze:** První prvek dvojice timestamp/value je klíčem stabilního řazení. Pořadí časů rozhoduje také při stejné vzdálenosti dvou kandidátů od cíle. Bez změny dat na vstupu.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-750504bf18db05c0"></a>
### `percentile_linear`

**ID:** `SYMBOL-750504bf18db05c0` · **Umístění:** `backend/services/glucose_stats.py:613`

```python
percentile_linear(values, p: float)
```

Najde nevážený percentil lineární interpolací seřazených hodnot.

**Vstupy, výsledek, účinky a meze:** Odstraní None; prázdné → None, jediná hodnota se vrátí pro libovolné p. Jinak index p/100×(n−1), floor/ceil a interpolace. Rozsah p 0–100 se nevaliduje; například 200 nad dvěma body vyhodí IndexError. Pomocník obecného AGP a dalších výpočtů.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-bf1a53979bfd31fb"></a>
### `percentile_vazeny`

**ID:** `SYMBOL-bf1a53979bfd31fb` · **Umístění:** `backend/services/glucose_stats.py:631`

```python
percentile_vazeny(values, vahy, p: float)
```

Najde percentil při kladných časových vahách.

**Vstupy, výsledek, účinky a meze:** Zip hodnot/vah, vynechá None a nekladné váhy, seřadí dvojice podle hodnoty a váhy. Při různé délce zip tiše zkrátí, na rozdíl od _pary_s_vahou. Bez párů None, jeden pár jeho hodnota. Interpoluje mezi středy váhových intervalů po normalizaci krajních středů; stejné váhy dají lineární percentil. Vně pozic vrátí krajní hodnotu, takže p mimo 0–100 se saturuje. Nulové váhy nemají bodový fallback.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

<a id="symbol-cf78a637b6ffae25"></a>
### `agp_percentiles`

**ID:** `SYMBOL-cf78a637b6ffae25` · **Umístění:** `backend/services/glucose_stats.py:673`

```python
agp_percentiles(rows, percentiles=(5, 25, 50, 75, 95), block_minutes: int=5, min_per_block: int=2) -> list
```

Sestaví obecný bodový AGP profil podle hodin dodaného času.

**Vstupy, výsledek, účinky a meze:** Vstupní řádky rozdělí podle (hour×60+minute)//block_minutes, výchozí 5 min. Vynechá chybějící čas/hodnotu a blok s méně než min_per_block výchozími 2 body. Nepožaduje různé dny. Procentily výchozí 5/25/50/75/95 počítá neváženě; vrací sloty vzestupně s hour_minute v hodinách. Nemění pásmo. Block_minutes 0 vyhodí. Aktivní reportové AGP má vlastní 15min váženou cestu a datové brány; tento helper ji nenahrazuje.

**Souvislosti:** [Matematické vzorce](../../medicina/statistiky.md), [čas a pokrytí](../../medicina/cgm-a-cas.md), [kontrakty a hodinkové okno](../../technika/cgm-statistiky-knihovna.md).

