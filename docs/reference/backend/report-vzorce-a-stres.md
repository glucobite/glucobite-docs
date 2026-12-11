# Reference vzorců, hodinových oken, bazálu a stresu

[Reference](../README.md) · [Modulový kontext](../../technika/report-vzorce-a-stres.md) · [Korelační pravidla](../../medicina/report-souvislosti.md)

15 jednotlivých definic: skládání karet, hodinové a noční datové brány, kruhový čas bazálu, generické denní/týdenní korelace, stresové párování a starší jednoduchý Pearson. Používají skutečné již popsané knihovní a překladové závislosti, které nejsou nové karty.

## Modul `backend/routers/export_report.py`

<a id="symbol-edd14d1c514b7075"></a>
### `_detect_patterns`

**ID:** `SYMBOL-edd14d1c514b7075` · **Umístění:** `backend/routers/export_report.py:2345`

```python
_detect_patterns(advanced: dict, *, age_group: str | None=None) -> list[dict]
```

Z již spočteného advanced sestaví vysvětlující karty souvislostí pro report. Vlastní dávky, epizody nebo korelace znovu nepočítá; o konečném výřezu hlavního boxu rozhoduje až renderer.

**Vstupy, výsledek, účinky a meze:** Vrací nejvýše 11 karet v pevném pořadí: malé korekce; noční podíl hypo; bazál/noční TBR; ranní vzestup; hypo po korekci; inzulin při nižším Wellness Score; hodinová hypo okna; čtyři korelace Fable. Každá má icon/title/text/tone, korelace navíc sledujeme a metadata. Prahy jsou tabulkou modulového kontextu, popisy pocházejí ze skutečného CS katalogu přes _tr. age_group je explicitní argument, None znamená standardní větev; advanced.user_profile zde věk nenahradí. Chybějící dílčí dict bere jako prázdný, ale nevaliduje libovolné typy a chyby formátování se šíří. Známá úspěšnost korekcí 0 se z doplňující věty vynechá stejně jako None kvůli truthiness; karta může existovat dál. Známá korelace r=0 se naopak ponechá. Funkce nemění vstup, neodešle zprávu a neposkytuje automatickou změnu léčby.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-94a3206949016d45"></a>
### `_pokryti_useku_pct`

**ID:** `SYMBOL-94a3206949016d45` · **Umístění:** `backend/routers/export_report.py:2579`

```python
_pokryti_useku_pct(ts_list, od_local: datetime, do_local: datetime) -> float
```

Převede časovou podporu CGM bodů na procento konkrétního místního úseku. Používají jej hodinové a noční brány i denní korelace.

**Vstupy, výsledek, účinky a meze:** Obě vědomé hranice převede do UTC a spočítá skutečné minuty; nekladná délka vrátí 0. Jinak gs.pokryti_casem(ts_list,okno) poskytne minuty a výstup je 100×pokryto/délka, bez vlastního zaokrouhlení a bez omezení na 100. Nevytváří senzorový či kvalitativní filtr ani nezahodí cizí body mimo okno; musí dostat už vybraný úsek. Používá pokrytí, nikoli součet R5 statistických vah; sdílená knihovna má pro oba účely odlišný algoritmus.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-918521461ff3a481"></a>
### `_hypo_hours_from_cgm`

**ID:** `SYMBOL-918521461ff3a481` · **Umístění:** `backend/routers/export_report.py:2591`

```python
_hypo_hours_from_cgm(cgm_rows, to_local, period_days: int | None=None) -> list
```

Najde nejvýše pět hodin dne s opakovaným podílem nízkých hodnot a dostatkem dat. Výsledek advanced.hypo_hours může vytvořit popisnou kartu konkrétních hodin.

**Vstupy, výsledek, účinky a meze:** Vyřadí chybějící čas/hodnotu, spočítá váhy nad celou řadou a rozdělí podle předané to_local. V hodině vyžaduje nezaokrouhlený TBR pod 3,9 alespoň 10 %, aspoň 3 různá místní data s nějakým podprahovým bodem a pokrytí hodiny ≥70 % nejméně v polovině period_days. Dny s nízkým bodem se zjišťují z hodnot i při nulové váze; časový podíl je vážený. period_days=None použije počet různých dat dodaných bodů; nekladný přímý počet sníží početní bránu pokrytých dnů na 0, takže běžný caller musí dát správné kladné období. Vrací dvojice hodina/TBR na 1 místo, seřazené sestupně podle již zaokrouhleného podílu a zkrácené na 5; shody zachovají původní pořadí vložených hodin. Nejde o detekci epizod nebo předpověď alarmu.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-901c3f556c425565"></a>
### `_hypo_hours_from_cgm.lambda#1`

**ID:** `SYMBOL-901c3f556c425565` · **Umístění:** `backend/routers/export_report.py:2630`

```python
lambda x
```

Řadicí callback seřadí nalezená hodinová okna od nejvyššího TBR.

**Vstupy, výsledek, účinky a meze:** Vrací zápornou druhou složku dvojice hodina/procento. Po seřazení vnější funkce vezme prvních 5. Nepřidává časový tie-breaker; shoda zaokrouhlených procent zůstane stabilní podle vstupního pořadí hodin.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-5cf0f7f831dc8199"></a>
### `_circular_typical_hour`

**ID:** `SYMBOL-5cf0f7f831dc8199` · **Umístění:** `backend/routers/export_report.py:2639`

```python
_circular_typical_hour(hours: list) -> dict
```

Odhadne jeden typický čas po 24hodinovém kruhu, míru soustředění a výrazné hodinové shluky. Používá jej popis časů bazálních dávek.

**Vstupy, výsledek, účinky a meze:** Převede hodiny na úhly a zprůměruje sin/cos. Délka výsledného vektoru r<0,5 nedovolí jeden střed: hour/spread_h=None. Jinak ze středového úhlu a mediánu zabalených odchylek určí typickou hodinu. spread_h je prvek seřazených absolutních odchylek na indexu floor(0,9×(n−1)), na 1 místo; není to směrodatná odchylka nebo maximum. Clusters jsou celé hodiny po round a modulo 24 s alespoň 25 % vstupů, seřazené vzestupně. Prázdný vstup má neznámý střed/rozptyl a r=0. Časy 23/1 se nesmějí průměrovat jako 12; tento helper je kolem půlnoci chápe sousedně. Nevaliduje rozsah cizích hodin; běžný caller předává místní hodinu+minuty/60.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-53d87dc3f697e53c"></a>
### `_circular_typical_hour._wrap`

**ID:** `SYMBOL-53d87dc3f697e53c` · **Umístění:** `backend/routers/export_report.py:2664`

```python
_wrap(x: float) -> float
```

Převede odchylku od kruhového středu do intervalu od −12 včetně do 12 bez pravého kraje.

**Vstupy, výsledek, účinky a meze:** Vrací (x+12)%24−12. Používá se při mediánovém posunu středu a odhadu absolutních odchylek. Odchylka přesně +12 se zobrazí jako −12, její absolutní vzdálenost zůstává 12. Žádná samostatná kontrola vzorku či klinická interpretace zde není.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-b5d308f67e91e182"></a>
### `_basal_nocturnal_insight`

**ID:** `SYMBOL-b5d308f67e91e182` · **Umístění:** `backend/routers/export_report.py:2675`

```python
_basal_nocturnal_insight(slow_doses, cgm_rows, to_local) -> dict
```

Připraví popis zaznamenaných bazálních dávek a nočního TBR pro souhrnnou kartu. Přijímá již vybrané bazální dávky a CGM, není to dávkovací kalkulačka.

**Vstupy, výsledek, účinky a meze:** Bez alespoň 10 dávek v 7 různých místních datech vrátí jen has_basal=False; tato hodnota znamená i nedostatek podkladu, ne potvrzenou absenci bazální léčby. Jinak spočítá typický čas po kruhu, spread_h/shluky a units_per_day jako součet zaznamenaných jednotek dělený počtem dat s dávkou, nikoli délkou celého reportu. Celou CGM řadu zváží, potom vybere noční hodiny 0≤h<06. Alespoň 3 noci s ≥70% pokrytím dovolí noc_tbr; pak podíl používá váhy VŠECH nočních bodů, nejen těchto kvalifikovaných nocí. Bez brány noc_tbr=None. Vrací také počty dávek/dní/čtení/nocí, typical_time a time_clusters; med_hour zaokrouhlí na celou hodinu modulo 24. Nevaliduje znovu is_prime/is_deleted/typ inzulinu a nenavrhuje dávku.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-80945d4f06403608"></a>
### `_compute_fable_correlations`

**ID:** `SYMBOL-80945d4f06403608` · **Umístění:** `backend/routers/export_report.py:2751`

```python
_compute_fable_correlations(cgm_rows, db, user_id: int, to_local, user_prefs=None) -> dict
```

Vytvoří čtyři denní či týdenní korelace nad dostatečně pokrytými CGM dny a genericky zvolenými denními wearables. Hlavní builder je předá vzorcům reportu.

**Vstupy, výsledek, účinky a meze:** CGM seskupí místně, ponechá dny s pokrytím ≥70 %, vypočte vážené standardní TBR a CV. Bez dne vrátí {} a resolver nevolá. Jinak ze stejných mezí min/max kvalifikovaného data načte resolved_daily pro hrv,sleep_score,steps s předanými user_prefs. Vrací HRV(D)/kroky(D) versus TBR(D+1), skóre spánku versus CV(D) a týdenní HRV versus týdenní CV; každý výsledek má společné r/n/interval/sílu/jiste. Pomocná _pearson zde deleguje moderní výpočet, nikoli starší _pearson_r. Týdenní průměry vznikají odděleně z dostupných dnů obou metrik, nemusí sdílet stejné dny ani úplný týden. Výjimky resolveru/math se šíří; teprve hlavní caller má try/except a při chybě uloží prázdný fable_corr bez přidání položky do degraded_sections. Běh ověřil explicitní RAM resolver, ne skutečnou DB/integraci.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-c0a63e2a48d971f0"></a>
### `_compute_fable_correlations._pearson`

**ID:** `SYMBOL-c0a63e2a48d971f0` · **Umístění:** `backend/routers/export_report.py:2791`

```python
_pearson(xs, ys)
```

Vnitřní obal použije společný moderní Pearsonův výpočet s intervalem nejistoty a pravidlem dostupnosti.

**Vstupy, výsledek, účinky a meze:** Přebírá seznamy x/y a vrací korelace_s_nejistotou s výchozím minimem 8 párů. Používají jej denní lag, stejné datum a agregované týdny. Nepřekopírovává vzorec a není totožný se starším helperem _pearson_r, který vrací samotnou nulu i bez dostatku dat.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-5611ebea45b4e9d2"></a>
### `_compute_fable_correlations._lag`

**ID:** `SYMBOL-5611ebea45b4e9d2` · **Umístění:** `backend/routers/export_report.py:2794`

```python
_lag(src, tgt)
```

Spáruje zdroj daného dne s cílovým standardním TBR následujícího kalendářního dne.

**Vstupy, výsledek, účinky a meze:** Pro každé datum ve src zkusí d+1 ve tgt a obě hodnoty přidá do seznamů pro moderní _pearson. Nehledá nejbližší chybějící den, nedělá interpolaci a n označuje skutečně společné dvojice. Resolver má stejné od/do jako kvalifikované CGM dny, takže první cílový den nemá přidaný předchozí zdroj mimo toto rozmezí.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-30bd2d8a70e886ff"></a>
### `_compute_fable_correlations._same`

**ID:** `SYMBOL-30bd2d8a70e886ff` · **Umístění:** `backend/routers/export_report.py:2803`

```python
_same(a, b)
```

Spáruje dva slovníky na přesně společném klíči a předá hodnoty moderní korelaci.

**Vstupy, výsledek, účinky a meze:** U denních vztahů je klíčem datum, u týdenních dvojice ISOrok/týden. Řídí se pořadím prvního slovníku; nepřidává chybějící dny ani sám neověřuje pokrytí. Agregované týdenní hodnoty již mohou vycházet z rozdílných podmnožin dnů.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-4b24a828ef1a0d7b"></a>
### `_compute_fable_correlations._weekly`

**ID:** `SYMBOL-4b24a828ef1a0d7b` · **Umístění:** `backend/routers/export_report.py:2811`

```python
_weekly(dmap)
```

Seskupí denní mapu podle ISOroku a čísla týdne a zprůměruje dostupné hodnoty.

**Vstupy, výsledek, účinky a meze:** Klíčem je d.isocalendar()[:2], nikoli rok prostého data nebo týden dlouhý přesně 7 měřených dnů. Použije obyčejný průměr každé vlastní skupiny bez minima počtu dnů a bez vážení jejich pokrytím. Skupiny druhé metriky se sestaví zvlášť; shodu týdnů řeší až _same.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-fac99c284c0a0035"></a>
### `stres_tir_po_dnech`

**ID:** `SYMBOL-fac99c284c0a0035` · **Umístění:** `backend/routers/export_report.py:2829`

```python
stres_tir_po_dnech(garmin_body: list, cgm_body: list) -> dict
```

Porovná denní průměr Garmin stresu se standardním časem v rozmezí v dostatečně pokrytých CGM dnech. Počet korelačních párů představuje dny, nikoli sousední vzorky.

**Vstupy, výsledek, účinky a meze:** Stres=None vynechá, ostatní hodnoty včetně 0 převede na float a zprůměruje v místním dni. Pro každý společný den vyžaduje časové pokrytí CGM ≥70 %, pak spočítá standardní TIR s oříznutými vahami. Denní stress a tir nejprve zaokrouhlí na 1 místo a tyto hodnoty dá do společné korelace s minimem 8 dnů. Vrací její r/n/interval/sílu/jiste a navíc pairs s date/stress/tir a jednotka=dni. Samo nefiltruje účet, senzor či kvalitu ani nemá reportové od/do; musí dostat vybraná data. Nezjišťuje směr příčiny a neověřuje validitu libovolné hodnoty stresu.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-9f0f060b479a825d"></a>
### `calc_stress_cgm_corr`

**ID:** `SYMBOL-9f0f060b479a825d` · **Umístění:** `backend/routers/export_report.py:2871`

```python
calc_stress_cgm_corr(user_id: int, db, since: datetime) -> dict
```

Načte Garmin stres a CGM pro denní korelaci a přidá interpretaci dostupnosti či síly. Hlavní builder jej volá se začátkem reportového období.

**Vstupy, výsledek, účinky a meze:** První SQL filtruje účet, timestamp≥since a nenulový stres; bez Garmin řádků vrátí r=None,n=0,pairs=[] a překlad nedostatku dat bez druhého query; v této větvi chybí některá pole moderního korelačního výstupu, například ci_low/sila/jiste. Druhý filtruje účet,timestamp≥since a dynamické CGM_SENSOR_ONLY, které předpokládá již nastavenou arbitráž kontextu. Oba dotazy řadí podle timestamp. **Nemají horní časovou mez**, takže mohou přidat dostatečně pokrytou část dne za period_to zbytku reportu. Funkce to následně sama neořízne. Sestaví denní dvojice, deleguje stres_tir_po_dnech a doplní interpretaci přes skutečný katalog. Chyba DB či matematiky se šíří. RAM query/result nosič není skutečné načtení DB nebo celé sestavení reportu.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

<a id="symbol-2a5681686edee57b"></a>
### `_pearson_r`

**ID:** `SYMBOL-2a5681686edee57b` · **Umístění:** `backend/routers/export_report.py:2906`

```python
_pearson_r(pairs: list[tuple]) -> float
```

Ponechaný jednoduchý helper vrátí samotný Pearsonův koeficient ze seznamu dvojic. V současném exportním modulu pro něj není nalezené aktivní volání; moderní denní a týdenní korelace používají jiný helper s nejistotou.

**Vstupy, výsledek, účinky a meze:** Při méně než 3 dvojicích nebo nulovém rozptylu vrací 0,0, jinak koeficient na 3 desetinná místa. Výsledek nemá n, interval ani samostatný příznak dostupnosti, takže tato nula není automaticky prokázaná nulová souvislost. Typy a konečnost dvojic nevaliduje; chybné hodnoty mohou vyhodit. Číslo je bezrozměrné, nepřevádí fyzikální jednotky.

**Souvislosti:** [Vzorce a stresový datový průchod](../../technika/report-vzorce-a-stres.md), [korelace](../../medicina/report-souvislosti.md), [CGM podklad](../../technika/report-cgm-vyber-a-pokryti.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-vzorce-stres-20261023).

