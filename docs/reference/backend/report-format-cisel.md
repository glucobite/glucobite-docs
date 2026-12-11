# Reference formátování čísel v HTML reportu

[Reference](../README.md) · [Technický výklad](../../technika/report-format-cisel.md) · [Jak report číst](../../uzivatel/report-a-sdileni.md) · [Hlavní renderer](report-skladani.md)

Reference popisuje zobrazovací formátovače serverového HTML a lokálního textu interaktivních denních karet. Výběr dat, aritmetické producenty, klinické prahy a skutečnou nasazenou variantu je nutné číst odděleně; [evidence vydání](../../zmeny/vydani.md) nevyplývá ze samotného zdrojového kódu. Anglická větev je technický kontrakt, veřejná reportová cesta ve zkoumaném zdroji vynucuje češtinu.

## Čtyři různé úlohy formátování

| Úloha | Helper | Co zachová | Co neřeší |
|---|---|---|---|
| pevný počet míst | `_cislo_cz_d73(x, des)` | předchozí `float` formát a jeho zaokrouhlení | chybějící, nečíselné a nekonečné vstupy |
| pevný počet míst a znaménko | `_cislo_cz_znam_be4(x, des)` | `+`/`-`, počet míst a hodnotu | význam znaménka, konečnost, jednotku |
| již připravená jednotlivá hodnota | `_cislo_cz_raw_be4(v)` | přesný `str(v)`, bez nového zaokrouhlení | obecné lokalizační formátování a validaci |
| hotový datový text | `_text_cz_be4(s)` | celý řetězec kromě vyhovujících desetinných podřetězců | překlad, HTML bezpečnost a rozpoznání každého možného číselného zápisu |

Všechny čtyři cesty nakonec čtou `_DESETINNA_CARKA_D89`. Dekorátor `_s_jazykem_cisel_d89` jej po dobu `_build_html` nastaví podle normalizovaného `locale` a ve `finally` obnoví předchozí hodnotu. Přímé volání helperu mimo renderer proto musí mít správně nastavený kontext; samotný anglický text argumentu jazyk neurčuje. České texty dat reportu z katalogu `report.*` dostávají čárku jinou cestou, už při překladu v `export_report.py` (od backendu 1.54.0, viz [`DESETINNA_CARKA_PREFIXY`](jazyk-reportu.md#symbol-5c6b82ec0178b978)); oddělovač tam určuje překladač, nikoli tento kontext.

## Nové symboly

<a id="symbol-cf2b4d3fb3ec9c9b"></a>
### `_cislo_cz_znam_be4`

**ID:** `SYMBOL-cf2b4d3fb3ec9c9b` · **Umístění:** `backend/routers/report_html.py:2635–2637`

```python
_cislo_cz_znam_be4(x, des: int=1) -> str
```

Vytvoří číslo s povinným znaménkem a pevným počtem desetinných míst, potom pouze přizpůsobí oddělovač aktivnímu jazyku reportu.

**Vstupy:** `x` musí být převoditelné přes `float`; `des` se předává formátovacímu mini-jazyku Pythonu. Výchozí přesnost je jedno místo.

**Výsledek:** Český kontext například vrátí `+1,8` nebo `-0,45`; nečeský `+1.8` nebo `-0.45`. Zaokrouhlení je stejné jako u dřívějšího `f"{float(x):+.{des}f}"`.

**Účinky:** Žádné I/O ani mutace vstupu. Čte pouze jazykový `ContextVar`.

**Chyby a meze:** `None`, nečíselný text nebo neplatné `des` mohou vyvolat výjimku. Funkce nekontroluje `NaN` ani nekonečno; jejich text neobsahuje desetinnou tečku a zůstane zvláštním textem Pythonu. Znaménko není hodnocení zlepšení nebo zhoršení.

**Souvislosti:** Používá se pro korelace a intervaly, odchylku teploty, bias, rozdíly a další již vypočtené hodnoty. Výpočet rozdílu ani korelace není součástí helperu.

<a id="symbol-44488da716381e5f"></a>
### `_cislo_cz_raw_be4`

**ID:** `SYMBOL-44488da716381e5f` · **Umístění:** `backend/routers/report_html.py:2640–2648`

```python
_cislo_cz_raw_be4(v) -> str
```

Zachová textovou podobu jedné již připravené hodnoty a v českém kontextu změní pouze desetinnou tečku na čárku.

**Vstupy:** Libovolná hodnota. Nejprve vždy vznikne `s = str(v)`.

**Výsledek:** Boolean a celý nečeský kontext vracejí `s` beze změny. V českém kontextu se tečka nahradí u každého `float` nebo u textu, který celý odpovídá regulárnímu výrazu záporného či nezáporného desetinného čísla. Celé číslo, `None`, `True`, text s jednotkou, exponentem nebo počátečním `+` se tímto pravidlem obecně nepřepisuje.

**Účinky:** Bez I/O. Pracuje s novým řetězcem.

**Chyby a meze:** Helper nezaokrouhluje, nekontroluje rozsah ani konečnost. `float('nan')` a `float('inf')` se zobrazí jako `nan`/`inf`; není zde náhrada chybějící hodnoty pomlčkou. O bezpečném vložení do HTML rozhoduje volající — některá místa navíc používají `_esc`, jiná vkládají známý interní výstup přímo.

**Souvislosti:** Používá dodané hodnoty TIR, BMI, AGP, snapshotů, nadirů a několika reportových souhrnů, které se dříve vkládaly jako holé `{v}`.

<a id="symbol-c34e67c59302e725"></a>
### `_text_cz_be4`

**ID:** `SYMBOL-c34e67c59302e725` · **Umístění:** `backend/routers/report_html.py:2651–2656`

```python
_text_cz_be4(s) -> str
```

Převede desetinné podřetězce uvnitř hotového datového textu, aniž text znovu parsuje jako jednu hodnotu.

**Vstupy:** Pouze `str` vstup se v českém kontextu mění. Jiný typ nebo nečeský kontext se vrací beze změny, tedy případně i jako neřetězcový objekt navzdory anotaci.

**Výsledek:** Regulární výraz hledá nepřiléhající tvar `-?celá.desetinná` a nahradí v něm tečku čárkou. Například `dávky 2.5 + 1.0 U` přejde na `dávky 2,5 + 1,0 U`. Čas `10:40` nemá tečku. Vícedílná verze `1.50.0` je chráněná kontrolou sousední tečky a číslice. Funkce nemění slova ani jednotky.

**Účinky:** Bez I/O; vrací výsledek `re.sub`.

**Chyby a meze:** Není to obecný parser lokalizovaných čísel. Tečka mezi dvěma číslicemi v libovolném známém textu může být převedena, pokud projde hraničními podmínkami; proto se helper používá jen na vymezené interní popisy dávek a vzorců. Neprovádí HTML escapování, překlad, zaokrouhlení ani kontrolu pacientských hodnot.

**Souvislosti:** Volajícími jsou hotové popisy dávek, hypo vzorce a několik popisů sekcí. Samotný helper neovlivňuje data, z nichž text vznikl.

## Změněné existující symboly

Podrobné významy zůstávají ve svých původních referencích; zde je přesná run2b delta:

- [`_snap_arrow`](report-prahy.md#symbol-ee16664b156861bc) zachovává rozhodnutí o směru, barvě a prahu; pouze číselnou deltu předává `_cislo_cz_d73`.
- [`_build_snapshot_trend_section`](report-prahy.md#symbol-57677b9574cef9b3) a jeho [`_cell`](report-prahy.md#symbol-bd3bdf17192833c9) zobrazují českou čárku také v buňkách a osobních mezích. Průměr zůstává na dvě místa, běžné metriky na jedno a senzor na nula míst.
- [`build_tir_scale_note`](report-prahy.md#symbol-d7d66fe786673994) formátuje osobní meze a osobní TIR pevně na jedno místo; dodaný standardní TIR pouze přizpůsobí oddělovači a nově jej nezaokrouhluje.
- [`tbr_bazal_text_r17`](report-popisky.md#symbol-4e54f3832e156b0f) používá společný jazykový kontext i v anglické větvi. V rendereru zůstává česká čárka a anglická tečka; přímý caller musí kontext nastavit sám.
- [`korelace_s_intervalem_text`](report-souvislosti.md#symbol-e8165430461306e6) zachovává znaménko a dvě místa, ale používá čárku jen v českém kontextu.
- [`_build_html`](report-skladani.md#symbol-cf64a715546183f0) používá formátovací helpery ve vymezených serverových interpolacích a lokální `nc` v interaktivních denních kartách. Současný doplněk má [šest konkrétních oblastí](../../technika/report-format-cisel.md#soucasne-oblasti-formatovani); neznačí nové ověření celého rendereru.

## Co se touto změnou nedokládá

Formátovací callery nevytvářejí nové dávkové nebo klinické hodnoty. Souřadnice, CSS a datové hodnoty grafů si ponechávají strojový zápis s tečkou; vybrané textové popisky mohou být lokalizované. Testový `_txt` odstraní skripty a tagy včetně atributů; český další filtr zvlášť zpracuje literaturu a povolené výjimky. Filtr nečte hodnoty atributů `title`, ale může zachovat vnitřní text SVG prvku `<title>`. Sám neprokazuje zobrazení nápovědy ani pozdější JavaScriptové vykreslení.

`None`, `NaN` a nekonečno nemají jednu společnou politiku. Některé existující callery hodnotu předem potlačí nebo nahradí pomlčkou, nové helpery samy obecnou ochranu nepřidávají. Platnost každého údaje zůstává odpovědností producenta a konkrétní zobrazovací větve.

<a id="symbol-83b79192e658462b"></a>
<a id="denni-karty-nc"></a>
## Lokální JavaScriptová role `nc` v denních kartách

Tato lokální JavaScriptová funkce patří k dennímu IIFE generovanému existujícím `_build_html`. Má vlastní stabilní inventární identitu; obě jazykové textové definice tvoří jednu roli. Pythonový renderer ji odkazuje ze svého úzce vymezeného doplňku. Ostatní starší helperové karty se tím znovu nepřebírají.

**Účel:** Převede jednu již připravenou hodnotu na text v interaktivních denních kartách podle jazyka reportu.

**Vstupy:** Vstup v v JavaScriptu a při generování zvolený jazykový ContextVar. Větev se volí při sestavení HTML; nejsou to další dotazy na server nebo pacientská nastavení.

**Výstup:** Pro null nebo undefined prázdný řetězec; jinak String(v), v české větvi s první tečkou nahrazenou čárkou. Žádný pevný počet desetinných míst se nepřidává.

**Postup:** Python připraví jednu ze dvou definic const nc. Lokální funkce nejdřív zkouší v==null; při true vrací prázdný text. Česká definice provede String(v).replace první tečky, nečeská jen String(v). Osy dostávají výsledek již dříve používaného toFixed(1).

**Účinky:** Samotná role nic neukládá a neprovádí IO. Text předává callerům v innerHTML, anotaci dávky a tick callbackům; není HTML escaper.

**Chyby a meze:** Nemá vlastní catch, validaci konečnosti ani normalizaci záporné nuly. NaN/Infinity mohou zůstat textem. Nullish text není nula; prázdný výsledek sám nedokládá dostupnost hodnoty. Převod nevhodného objektu nebo toFixed v calleru může selhat.

**Volající:** TIR a průměr denní karty, částka bolusu v m249_warning, label dávky při původní podmínce dp.amount>=4 a dvě osy po toFixed(1). Tato role je lokální uvnitř IIFE denních profilů; ostatní grafové tooltipy tím automaticky nepřebírají čárku.

**Čas a souběh:** Synchronní JavaScript při pozdějším běhu příslušného grafového skriptu v prohlížeči. Při for_pdf=True se společný chart_script nevloží. Bez vlastního časovače, cache, globálního nc nebo průkazu, že se skript skutečně vykonal.

[Přesná mapa šesti oblastí](../../technika/report-format-cisel.md#soucasne-oblasti-formatovani) a [omezení testových kontrol](../../technika/report-format-cisel.md#co-doklada-kontrola-cisel) spojují serverový text, browserový text a jejich různé důkazy.

## Evidence

Inventární identita: `SYMBOL-83b79192e658462b`, role `_build_html.@daily_profiles_number_text:nc`, ruční prototyp `nc(v) -> string`. Obě jazykové definice tvoří jednu lokální JavaScriptovou funkci v Pythonem generovaném řetězci (zdrojové řádky 7671–7672). Samostatná karta není výsledkem AST analýzy. Parametr nemá explicitní výchozí inicializátor: vynechání vede na `undefined` a prázdný text; nula na `0`. Číselné `4.0` se běžným JS převodem zobrazí jako `4`; jedno desetinné místo dodává teprve existující `toFixed(1)` v obou osách.


Ověření tohoto doplňku je statické čtení přesného zdroje a navazujících testových definic. Nebyl spuštěn renderer, test, prohlížeč nebo PDF. Projektové a historické běhy nejsou novými výsledky této dokumentace; jejich platnost a nasazení shrnuje [evidence vydání](../../zmeny/vydani.md).
