# Tříhodinová odezva jídla, AUC a nález chybějícího bolusu

[Medicínská příručka](README.md) · [Přepočet a ukládání](../technika/odezvy-jidel-a-prepocty.md) · [Čtení statistik](../technika/statistiky-jidla-api.md) · [Reference funkcí](../reference/backend/meal-auc.md)

**CALC-MEAL-AUC.** Tato karta popisuje meal_auc_service a tabulky MealResponse/MissedBolusEvent. Existuje vedle [vyhodnocení jídelního protokolu](hodnoceni-jidla.md). Oba výpočty používají CGM a mají některé společné pomocníky, ale jejich okna, výchozí hodnota i datové brány jsou odlišné. Není správné zaměnit AUC jednoho výstupu za druhý.

| Vlastnost | Statistická odezva této karty | Jídelní protokol |
|---|---|---|
| Základní okno | 0–180 minut | 0–240 minut |
| Baseline | Minimum stejného zdroje v−30 až 0 minutách. | Nejbližší bod v±7,5min, případně uložená hodnota nebo fallback. |
| Brána uložení výsledku | Jídlo staré nejméně 3h, baseline a alespoň 10 řádků v AUC okně. | Vlastní časové pokrytí a největší díra. |
| Pokrytí | Součet spojitelných sousedních intervalů do 20min /180min. | Sjednocení podpor±7,5min kolem bodů /240min. |
| Hlavní odvozený záznam | MealResponse, případně MissedBolusEvent. | Stav a metriky MealProtocol. |

## Jeden zdroj a dva různé výběrové kroky

Denní výpočet čte nesmazaná, nekalibrační a nemanuální CGM měření účtu se sdíleným filtrem quality_flag. Frozen, warmup, sensor_inactive a sensor_expired se vyřazují; trend_unreliable sám ne. Konkrétní sdílený filtr tohoto výpočtu nevylučuje mock. Řádky se řadí podle času, ale duplicity se pro počet a AUC neslučují.

Pro konkrétní jídlo se nejprve použije stejný selector zdroje jako u protokolu: posuzuje body v0–240 minutách. Má-li vybraný senzor výsledek, použije se tato jediná rodina zdroje. Pokud žádný senzor samostatně neposkytne požadované pokrytí, statistická služba má další fallback: vezme prioritní rodinu, pokud má body v−30 až+180 minutách; jinak rodinu s nejvíce řádky v tomto okně, při rovnosti lexikograficky vyšší ID.

Fallback počítá také baseline před jídlem a opakované časy. Není to nejvyšší časové pokrytí. Ani zde se dvě neúplné rodiny nespojí. Vybraná neúplná řada přesto může vytvořit MealResponse, pokud splní následující brány; dostatečnost pro srovnání se řeší odděleně. Rodina znamená normalizovaný zdroj, nikoli zaručeně jedno fyzické sériové číslo senzoru.

## Výchozí hodnota, plocha a vrchol

Pro jídlo mladší 180 minut se výpočet přeskočí. U staršího jídla je baseline nejnižší hodnota vybraného zdroje od 30 minut před jídlem do času jídla včetně. Bez ní odezva nevznikne. V okně 0–180 minut musí být alespoň 10 řádků; nevyžaduje se 10 různých časů.

Pro sousední časově seřazené body `a,b` je příspěvek AUC:

```text
Δt = (čas_b − čas_a) v minutách
příspěvek = [max(0, CGM_a − baseline) + max(0, CGM_b − baseline)] / 2 × Δt
```

Použijí se jen úseky s0<Δt≤20 minut. Delší díra se nepřemostí, nulový nebo záporný rozestup nepřispěje. Výsledek je součet v mmol/l·min, zaokrouhlený na jedno místo. Ořezání na nulu se provede v koncových bodech před lichoběžníkem; nejde o analytické rozdělení úseku přesně v místě průchodu baseline.

Vrchol je maximum v0–180 minutách, i když vznikl na odděleném úseku za větší dírou. Čas vrcholu je odstup prvního maxima od jídla převedený na celé minuty. Baseline a vrchol se ukládají na dvě desetinná místa. Časování bolusu je samostatný údaj; AUC jím není dělené ani jinak normalizované.

Syntetický příklad: baseline 5 mmol/l a deset bodů s hodnotou 8 po 20 minutách od 0 do 180 dává 540 mmol/l·min a100% pokrytí. Pokud je baseline 6 a po jídle jsou body v10min s4, ve 20min s8 a pak po10min s6, první dva úseky přispějí po 10; celková plocha je 20. Právě ořezávání koncových bodů vysvětluje tento výsledek.

## Pokrytí a srovnatelnost

Pokrytí používá stejnou podmínku sousedního intervalu jako AUC. Po ořezu na 0–180 minut a seřazení časů se sečtou délky 0<Δt≤20. Podíl se převede na procenta a omezí nejvýše na 100. Jediný bod pokrývá 0, protože sám nevytváří úsek. Duplicita také nepřidává trvání.

Rozdíl mezi bránou uložení a srovnáním je podstatný. Deset řádků se stejným časem může projít počtovou branou, uložit AUC0 a pokrytí 0, ale nebude srovnatelné. Ukládání proto není dokladem dostatečné reprezentativnosti křivky.

Pro srovnávání jídel platí MIN_POKRYTI_SROVNANI_PCT=70. None neprojde. Python helper a SQL podmínka srovnávají uložené cgm_coverage_pct; tato hodnota je zaokrouhlená na jedno místo. Syntetických 69,96 % se uložilo jako 70,0 % a brána je přijala, ačkoli přímé porovnání nezaokrouhlené hodnoty s70 by neprošlo. Čistota sezení a další výběrové podmínky jsou odpovědností konkrétního čtenáře; samotný helper kontroluje pouze pokrytí.

Tříhodinové okno,20minutová mez, minimum 10 řádků i70% práh jsou pravidla této implementace. Tato karta z jejich hodnot nevyvozuje obecnou klinickou validaci srovnání jídel.

## Sezení a příznak čisté odezvy

Jídla jednoho načteného dne se spojují do sezení, pokud mezera od posledního jídla aktuálního sezení nepřesáhne 15 minut. Řetězec 0,15,30 minut tedy tvoří jedno sezení, přestože od prvního jídla uplynulo 30 minut.

Is_clean je true pro první sezení daného dne nebo pokud **začátky** dvou sousedních sezení dělí alespoň 180 minut. Není to odstup od posledního jídla předchozího sezení. Po sezení s jídly 0,15,30 minut je další začátek 180 minut označen čistý, přestože od posledního jídla uplynulo jen 150 minut. Začátek 179 minut neprojde.

Sezení se sestavují pouze z jídel vybraného dne. První jídlo po UTC půlnoci může být označeno čisté i při jiném jídle krátce před půlnocí. Buffer CGM a dávek tuto hranici seznamu jídel nemění. Is_clean proto popisuje konkrétní algoritmus, nikoli úplnou fyziologickou izolaci jídla.

## Navázaná dávka a nález chybějícího bolusu

Za bolus se považuje rychlá dávka navázaná přes meal_event_id. Nestačí volná dávka časově poblíž. Používá se společná množina rychlých typů včetně názvů přípravků a porovnání bez ohledu na velikost písmen. Smazané dávky a prostřiky se vyřadí. Při více navázaných dávkách určí časování nejbližší; při stejné vzdálenosti dřívější. Rozdíl dávka minus jídlo se převádí na celé minuty směrem k nule, takže−0,9 minuty dá 0.

Vstupní dotaz dávek je omezen bufferem jednu hodinu před a po **celém dni**, nikoli±60 minut kolem každého jídla. Navázaná dávka dvě hodiny po poledním jídle může být uznána. Dávka za hranicí denního bufferu se do výpočtu nedostane, i když má vazbu na jídlo. Starší konstanta BOLUS_WINDOW_MIN=60 již párování neřídí.

Teprve po splnění brány odezvy se u jídla bez navázané rychlé dávky zjišťuje vzestup: maximum vybraného CGM v0–90 minutách minus baseline. Nález vznikne od 2,5 mmol/l včetně. Severity je mild pod 4, moderate od 4 do pod 6 a severe od 6. Hranice se posuzují před zaokrouhlením vzestupu na dvě místa;3,999 se může uložit jako 4,00 s klasifikací mild.

Maximum až po 90 minutách může ovlivnit AUC a vrchol, ale samo nevyvolá tento nález. Ani nový nález není důkazem skutečně nepodané dávky: důležité jsou záznam, synchronizace a správná vazba. Potvrzení nálezu je samostatné pole. Chybějící CGM neprokazuje zánik staršího potvrzeného nálezu; [pravidla přepočtu](../technika/odezvy-jidel-a-prepocty.md) proto rozlišují, co lze bezpečně odstranit.

## Rozsah důkazu

83 kontrol zahrnulo původní výpočty, sdílený výběr zdroje a skutečné SQL operace nad syntetickou SQLite v paměti. Ověřeno opakované uložení, zachování confirmed, cílené mazání, datové brány, zaokrouhlení a mezní časové úseky. Neproběhlo klinické ověření, produkční přepočet ani test PostgreSQL souběhu. Podrobné funkce jsou v [referenci](../reference/backend/meal-auc.md).

[Reportový popisek vynechaných jídel](../technika/report-popisky.md) přebírá hranici pokrytí ze společné služby. Říká, že jídlo nelze srovnat, nikoli že mělo dobrý výsledek; sám počet ani pokrytí nepřepočítává.


## Reportový součet po místních dnech

[denni_auc_jidel_b245](../technika/report-isf-auc.md) sčítá hotové MealResponse plochy v původních mmol/L·min podle místního dne jídla. Nevytváří novou baseline či integraci, neprovádí vlastní pokrytí/čistotu/deduplikaci a známá 0 zůstává odlišená od chybějícího dne. Navazující poměry TDD/AUC mají samostatné výběry a nelze je ztotožnit s novým měřením inzulinové rezistence.


## Převzetí do žebříčku a PPG reportu

[Reportové jídelní karty](../technika/report-korekce-a-jidla.md) ukazují, jak se hotové AUC a peaky dále vybírají. Žebříček má sdílenou 70% bránu a 90denní období, PPG vlastní coverage bránu nepřidává. Vrchol 0–180 minut se v PPG znovu nezkracuje na dvě hodiny, ačkoli současná karta takový text používá (FIND-D3-670). Početní contribution mezi top10 rovněž není celkový čas CGM nad rozmezím (FIND-D3-669).
