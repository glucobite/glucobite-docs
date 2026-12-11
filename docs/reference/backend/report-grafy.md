# Grafy a číselné popisky reportu — reference

[Reference](../README.md) · [Grafy a jejich význam](../../technika/report-grafy.md)

22 definic, 109 konečných izolovaných kontrol a 10 kontrol syntetické miniatury v prohlížeči. Původní AGP producent, váhy, celá větev SVG miniatury a vybrané části volajícího. Celý report ani SQL nebyly vykonány.

Definice z report_html.py byly 20. října porovnány s novým zdrojem. Dřívější zkoušky nezměněných těl zůstávají datovaným důkazem; současnou českou jazykovou bránu pokrývá 43 nových izolovaných kontrol. Tato poznámka neuzavírá případný přezkum jiných souborů na stejné stránce ani celé tělo _build_html.


**Platnost popsaných částí export_report:** celý rozdíl zdroje porovnán 23. října. Přidán již dříve ověřený helper veřejné adresy a jeho jediné volání při sestavení odkazu; zbytek AST shodný. Aktuální otisk má všech 15 dosavadních karet. Soubor obsahuje 264 definic, z nichž 249 stále čeká na vlastní významový výklad. Toto není dokončení celé datové vrstvy reportu. [Rozsah kontroly](../../vyvoj/overeni-dokumentace.md#overeni-export-report-adresa-20261023).

## Modul `backend/routers/report_html.py`

<a id="symbol-0f103941e848659a"></a>
### `_build_html._ew_fmt_hour`

**ID:** `SYMBOL-0f103941e848659a` · **Umístění:** `backend/routers/report_html.py:3909`

```python
_ew_fmt_hour(h)
```

Převede desetinnou hodinu stravovacího okna na text hodin a minut.

**Vstupy, výsledek, účinky a meze:** None vrací pomlčku. Z h vezme int(h), minuty round((h−hh)×60), obě části vypíše alespoň dvouciferně. Nenormalizuje přetečení minut ani den:24 vrací 24:00 a syntetické 16,999 vrací 16:60. Současný producent průměrných hodin je zaokrouhluje na dvě místa; tato sonda neprokazuje produkční výskyt. Volající zobrazuje první/poslední jídlo, pracovní/víkendové průměry a nastavený cíl. Nevlastní časové pásmo ani datum.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-d94abeed10af87ca"></a>
### `_build_html._hypo_rate_fmt`

**ID:** `SYMBOL-d94abeed10af87ca` · **Umístění:** `backend/routers/report_html.py:4640`

```python
_hypo_rate_fmt(_v)
```

Vypíše předanou četnost hypoglykémie na jedno desetinné místo.

**Vstupy, výsledek, účinky a meze:** None vrátí HTML pomlčku. Jinak číselný formát 1 místo a při uzavřeném _hypo_carka nahradí tečku čárkou. Nezaokrouhluje vstupy pro jiný výpočet, neurčuje jmenovatel ani četnost sám. Nenumerický vstup může selhat. Používá souhrnná interpretace četnosti; jednotka a počet dní pocházejí z okolního textu.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-4d11360da0e5337a"></a>
### `_build_html._gw_bar`

**ID:** `SYMBOL-4d11360da0e5337a` · **Umístění:** `backend/routers/report_html.py:4779`

```python
_gw_bar(label: str, contrib: int | None, weight: int, icon: str, *, included: bool=True, why: str='', note: str='') -> str
```

Zobrazí příspěvek jedné složky Wellness včetně nehodnoceného stavu.

**Vstupy, výsledek, účinky a meze:** Label, příspěvek contrib, maximální weight a icon doplňují keyword included,why,note. None nebo included=False vrátí šedý nehodnocený řádek s důvodem, pomlčkou/maximem a případnou poznámkou. Známý příspěvek dává round(contrib/weight×100) při weight>0, jinak 0; barva z _gw_color. Nula je hodnocená. Procento neomezuje na 0–100 a interní texty neescapuje. Volají složky TIR,bez hypo,readiness,spánek,HRV; samotné skóre ani jeho dostupnost nepočítá.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-ec2ac8d347298cdd"></a>
### `_build_html._gw_num`

**ID:** `SYMBOL-ec2ac8d347298cdd` · **Umístění:** `backend/routers/report_html.py:4811`

```python
_gw_num(v, fmt='{:.0f}')
```

Formátuje číselné parametry důvodu nevyhodnoceného Wellness.

**Vstupy, výsledek, účinky a meze:** Vrací fmt.format(v), jen je-li v typu int/float; jinak HTML pomlčku. Výchozí fmt je celé číslo. Bool v Pythonu projde jako číslo, nesprávný formát může vyvolat výjimku. Používají se procento pokrytí, počet dní a požadovaná minima v low_coverage větvi. Neznámý údaj není nula; funkce nemění hodnoty dostupnosti ani skóre.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-b0a82aa3c31eab2f"></a>
### `_build_html._phase_bar_seg`

**ID:** `SYMBOL-b0a82aa3c31eab2f` · **Umístění:** `backend/routers/report_html.py:5500`

```python
_phase_bar_seg(color, pct, label)
```

Vytvoří segment skládaného pruhu fáze spánku.

**Vstupy, výsledek, účinky a meze:** Nejvýše nulové pct vrací prázdno, jinak HTML s šířkou pct %, dodanou barvou a textem label plus stejným procentem. Podíl nepočítá, nezaokrouhluje a neomezuje nad 100. Volající má vlastní guard dostupnosti všech hlavních fází a dopočet zbytku, který vykreslí až od 1 %. Barvy rozlišují fáze, helper nemá klinické referenční intervaly. Předpokládá interní text a číselný podíl.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-fda10e28468d0887"></a>
### `_build_html._hw_arrow`

**ID:** `SYMBOL-fda10e28468d0887` · **Umístění:** `backend/routers/report_html.py:6195`

```python
_hw_arrow(_t)
```

Najde šipku a text dodaného trendu HbA1c, hmotnosti nebo BMI.

**Vstupy, výsledek, účinky a meze:** Z uzavřené mapy vrací falling→klesá,rising→stoupá,stable→stabilní spolu s HTML šipkou a starší barevnou položkou. Neznámý klíč vrátí prázdnou šipku, původní neprázdný text nebo pomlčku a šedou. Současné zdravotní karty čtou pouze položky 0 a1, nikoli vrácenou barvu; tento volající byl vykonán. Funkce nespočítá trend z měření, nevyhodnotí prospěšnost poklesu a text neescapuje.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-48f7d0c0984db857"></a>
### `_build_html._lm_fmt`

**ID:** `SYMBOL-48f7d0c0984db857` · **Umístění:** `backend/routers/report_html.py:6402`

```python
_lm_fmt(_v, _dec)
```

Určí desetinný zápis laboratorní hodnoty nebo referenční meze.

**Vstupy, výsledek, účinky a meze:** Je-li _dec int, použije pevný počet desetinných míst; záporná přesnost selže. Jinak obecný formát g a při vědecké notaci náhradní celé číslo. Velké hodnoty tak nemají exponent; velmi malé nenulové hodnoty se mohou změnit na zobrazenou 0. Nemá vlastní validaci markeru či fyziologického rozmezí. Volá smyčka laboratoří pro hodnotu i obě meze, jejich jednotky a značky řeší samostatně. Nepřevádí desetinnou tečku podle locale.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-3bcd82f11f687e86"></a>
### `_build_html._cmp_num`

**ID:** `SYMBOL-3bcd82f11f687e86` · **Umístění:** `backend/routers/report_html.py:6614`

```python
_cmp_num(value) -> str
```

Vypíše počet měření či párových porovnání s oddělovačem tisíců.

**Vstupy, výsledek, účinky a meze:** Nejprve int(value), tedy odříznutí zlomku směrem k nule, potom původní _tisice_r18 v jazykovém kontextu reportu. Česky mezera, anglicky čárka. None nebo neplatný řetězec může vyvolat převodní chybu. Volá sekce porovnání CGM zdrojů; text HTML se do této funkce předávat nemá. Číslo nepřepočítává a neomezuje na nezáporné.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-41bb5bb44ac425c7"></a>
### `_build_html._trend_arrow`

**ID:** `SYMBOL-41bb5bb44ac425c7` · **Umístění:** `backend/routers/report_html.py:7080`

```python
_trend_arrow(current, previous, higher_is_better=True, unit='%', cz_cislo=False)
```

Vyjádří směr a velikost rozdílu proti předchozímu období neutrální šipkou.

**Vstupy, výsledek, účinky a meze:** PreviousNone vrací prázdný text a#666. Jinak diff=current−previous; abs(diff)<0,5 dává vodorovnou šipku bez čísla. Přesná 0,5 již směrová, s jedním místem a volitelnou jednotkou za nezalomitelnou mezerou, barva#455A64. Higher_is_better je ignorován. Číslo formátuje v obou větvích sdílený `_cislo_cz_d73` (český report čárka, anglická technická větev tečka); `cz_cislo` výsledek už nemění. Volající TIR používá p.b.,GMI/CV %,TDD U. CurrentNone musí vyřešit volající; funkce není předpověď ani klinický verdikt.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-cceb331ccebf5f2f"></a>
### `_build_html._fmt_date_cz`

**ID:** `SYMBOL-cceb331ccebf5f2f` · **Umístění:** `backend/routers/report_html.py:7574`

```python
_fmt_date_cz(iso_str: str) -> str
```

Přeskládá řetězcový začátek ISO data pro tištěný popisek.

**Vstupy, výsledek, účinky a meze:** Nepravdivý nebo kratší než 10 znaků vrací beze změny. Prvních 10 znaků rozdělí pomlčkou; při právě 3 částech je otočí na DD.MM.YYYY, jinak vrátí původní celý vstup. Nevaliduje kalendář, časové pásmo ani striktní formát, takže 2026-99-88 projde jako 88.99.2026. Používá popisky tabulek a posledních údajů. Žádný datetime parsing ani I/O.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-d0ef59c987434b33"></a>
### `_build_html._rbar`

**ID:** `SYMBOL-d0ef59c987434b33` · **Umístění:** `backend/routers/report_html.py:8898`

```python
_rbar(n, total, label)
```

Nakreslí neutrální pruh počtu příhod v jedné kategorii doby zotavení.

**Vstupy, výsledek, účinky a meze:** Pct=round(n/total×100), je-li total>0, jinak 0. Kladné n má procentní šířku s minimem 4 px a tučný počet; n<=0 ukáže0(0%) a nulovou šířku. Podíl neomezuje na 100. I n1/total1000 tak zůstane viditelné při zaokrouhlených 0 %. Všechny kategorie mají#78909C. Volající připouští histogram až od 3 příhod s potvrzeným koncem; helper tuto bránu sám nekontroluje.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-3909f7cf509b4023"></a>
### `_build_html._eff_px`

**ID:** `SYMBOL-3909f7cf509b4023` · **Umístění:** `backend/routers/report_html.py:8967`

```python
_eff_px(amt)
```

Převede množství záchranných sacharidů na vodorovnou souřadnici bodového grafu.

**Vstupy, výsledek, účinky a meze:** Vrací levý okraj + amt/rozsahX × kreslicí šířka z uzavřených proměnných. Jednotkou vstupu jsou gramy nebo pseudojednotky podle producenta, ne automaticky obojí. Neomezuje hodnotu ani zápornou souřadnici. Volají kruhy, trendová čára a popisky osy; rozměry a minima rozsahů určuje volající. Nulový rozsah by selhal, současné nastavení má kladné minimum.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-11f1e3b3c55dccbc"></a>
### `_build_html._eff_py`

**ID:** `SYMBOL-11f1e3b3c55dccbc` · **Umístění:** `backend/routers/report_html.py:8968`

```python
_eff_py(rec)
```

Převede dobu zotavení na obrácenou svislou souřadnici grafu.

**Vstupy, výsledek, účinky a meze:** Vstup rec je čas v minutách. Použije horní okraj +(1−min(rec,rozsahY)/rozsahY)×výška. Horní překročení ořízne, záporný rec neomezuje. Trendová čára omezí záporný odhad max(0,...) před voláním, bodová data nikoli touto funkcí. Volají kruhy,mřížka,popisky a trend. Sama nepočítá zotavení, nepotvrzuje konec epizody a nemá léčebný práh.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-cbb5b4e58c47a760"></a>
### `_build_html._eff_col`

**ID:** `SYMBOL-cbb5b4e58c47a760` · **Umístění:** `backend/routers/report_html.py:8971`

```python
_eff_col(rec)
```

Vrací jednotnou neutrální barvu bodů záchranných sacharidů.

**Vstupy, výsledek, účinky a meze:** Bez ohledu na rec včetněNone vždy#5C6BC0. Parametr zůstává kvůli volajícím kruhům a kompatibilitě. Barva nekóduje rychlost zotavení ani dosažení cíle. Nečte stav a nemá vedlejší účinky.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-97ceec9134946390"></a>
### `_build_html._ax`

**ID:** `SYMBOL-97ceec9134946390` · **Umístění:** `backend/routers/report_html.py:10985`

```python
_ax(hm)
```

Převede hodinu společného dne na vodorovnou souřadnici miniatury AGP.

**Vstupy, výsledek, účinky a meze:** Lineárně _lm + hm/24 × _pw. Aktuální rozvržení:28 + hodina/24×526. Neomezuje na 0–24 a neprovádí časový převod; producent již dodal lokální desetinnou hodinu. Volají body,polygony,křivka a mřížka miniatury. Výsledek je SVG souřadnice.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-8d84f13acd4bc40d"></a>
### `_build_html._ay`

**ID:** `SYMBOL-8d84f13acd4bc40d` · **Umístění:** `backend/routers/report_html.py:10986`

```python
_ay(v)
```

Převede glykémii na svislou souřadnici AGP s pevným vizuálním ořezem.

**Vstupy, výsledek, účinky a meze:** Omezí v na uzavřené rozmezí _y_min_agp až _y_max_agp a lineárně převrátí osu. Současně 2–16 mmol/L, y od 90 dole do 6 nahoře. Hodnoty mimo rozsah splývají s okrajem, jejich původní čísla tím nejsou změněna. Používají se i osobní cílové čáry. Chybějící hodnoty musí být vynechány před voláním.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-dad10d927ef1f457"></a>
### `_build_html._agp_pts`

**ID:** `SYMBOL-dad10d927ef1f457` · **Umístění:** `backend/routers/report_html.py:10992`

```python
_agp_pts(key)
```

Vybere známé percentily z již zředěného profilu miniatury.

**Vstupy, výsledek, účinky a meze:** Pro daný key prochází _agp_ds, vynechá záznam s get(key)None a převede hour_minute a hodnotu na float. Zachová pořadí, nevloží značku mezery a neověří konzistenci více percentilů. Neplatné časové pole může selhat. Používají p5,p25,p50,p75,p95. OdstraněníNone vede v následující jediné cestě ke spojnici přes chybějící slot, FIND613; samotný producent mezeru zachoval.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-631a207e18f6f445"></a>
### `_build_html._agp_poly`

**ID:** `SYMBOL-631a207e18f6f445` · **Umístění:** `backend/routers/report_html.py:11003`

```python
_agp_poly(fwd, bwd)
```

Spojí dvě percentilové řady do uzavřeného pásma miniatury.

**Vstupy, výsledek, účinky a meze:** První seznam převede souřadnicemi _ax/_ay dopředu, druhý v obráceném pořadí; čísla tiskne na jedno desetinné místo a spojí mezerou. Vrací obsah atributu points, nikoli celý polygon. Nepáruje hodiny, neřeší mezery ani různou délku hran. Volající kreslí p95/p5 a p75/p25 jen když oba seznamy nejsou prázdné. Dědí ořez osy a překlenutí vynechaných slotů.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-1b149f8bc885df61"></a>
### `_build_html._agp_line`

**ID:** `SYMBOL-1b149f8bc885df61` · **Umístění:** `backend/routers/report_html.py:11008`

```python
_agp_line(pts)
```

Sestaví jednu SVG cestu mediánu ze známých bodů.

**Vstupy, výsledek, účinky a meze:** Prázdný seznam vrátí prázdno. Jinak počáteční M a všechny další body L, souřadnice z _ax/_ay na jedno místo. Nezkoumá vzdálenost hodin a nezačíná nový podúsek po chybějícím slotu. Původní producent a celá větev se 14 syntetickými dny doložily spojení 11:30→12:30 přes neznámý slot 12:00 (FIND613). Nevytváří uložená měření; je to omezení obrázku.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-450e6ce52ad19032"></a>
### `_build_html._idx_val`

**ID:** `SYMBOL-450e6ce52ad19032` · **Umístění:** `backend/routers/report_html.py:11907`

```python
_idx_val(v, spocteno: bool, unit: str='') -> str
```

Zobrazí vypočtený index nebo výslovný nedostatek dat.

**Vstupy, výsledek, účinky a meze:** Pokud spocteno není pravdivé nebo vNone, vrátí pomlčku a text nedostatek dat. Jinak v na dvě místa a přímo připojená jednotka; mezera je odpovědností volajícího. Známé 0 přiTrue se zobrazí. Konkrétní MODD volající předává bool(modd), tedy 0 skryje, CONGA předává is notNone a některé rizikové indexy mají zvláštní dostupnost. Funkce sama indexy nepočítá ani nepozná, zda jejich producent uspěl.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Hodnotu formátuje `_cislo_cz_d73(v, 2)`: dvě desetinná místa, v českém reportu s čárkou (BE-4, jen zobrazení).

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

## Modul `backend/routers/export_report.py`

<a id="symbol-4404f15a0e22dcbc"></a>
### `_agp_block_index`

**ID:** `SYMBOL-4404f15a0e22dcbc` · **Umístění:** `backend/routers/export_report.py:51`

```python
_agp_block_index(ts: datetime) -> int
```

Zachová starší pětiminutový index pro ověřovací a časové testy.

**Vstupy, výsledek, účinky a meze:** Převede timestamp přes to_local a vrátí(hodina×60+minuta)//5. Čte kontext časového pásma, přes starší komentář nejde vždy o pevnou Prahu. Aktivní _agp_body používá 15minutový slot přímo a tento helper nevolá. Dohledaná volání jsou scripts/verify_report_offload.py a tests/test_report_timezone.py; jejich celé běhy zde nebyly spuštěny. Není aktuální specifikací reportového AGP. Žádný I/O.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).

<a id="symbol-39ec51284a23fa60"></a>
### `_agp_body`

**ID:** `SYMBOL-39ec51284a23fa60` · **Umístění:** `backend/routers/export_report.py:4350`

```python
_agp_body(readings, okno, *, s_mezerami: bool=False) -> list
```

Vytvoří aktivní časově vážený AGP profil s explicitními mezerami reportu.

**Vstupy, výsledek, účinky a meze:** Readings jsou předvybraná senzorová měření; okno=(od,do) omezuje krajní váhy, nenahrazuje SQL filtr. Vynechá value/timestampNone, spočte původní vahy_casem, zařadí podle místního 15minutového slotu, eviduje různé místní dny. Slot potřebuje>=7 dní a alespoň jednu kladnou váhu; percentily 5/25/50/75/95 z percentile_vazeny se zaokrouhlí 2 místa. S_mezeramiTrue zachová 96 slotů s None u nezpůsobilých;False je vynechá. Bez jediného způsobilého vrací[] v obou režimech. Neaplikuje celkovou bránu 10/14 dní, nenormalizuje klinické cíle. Volají oba AGP endpointy přes CPU wrapper; zde vykonán pure producent, neSQL.

**Souvislosti:** [Grafy a popisky](../../technika/report-grafy.md), [statistiky](../../medicina/statistiky.md), [barvy a cíle](../../medicina/report-prahy.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-grafy).
